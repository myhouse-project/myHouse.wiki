This is a summary of the myHouse roadmap and the new architecture, starting from the requirements and a high level design of the components. 

**The below has been the basic concept of what myHouse evolved to, that is [eGeoffrey](https://www.egeoffrey.com)**

# Requirements

Main themes to address with the new architecture, in order of priority:
1. **Robust installation/deployment**: new releases of a few of the 3rd party libraries and software myHouse is leveraging are not backward compatible (APScheduler, rtl433, etc.) causing installation issues. myHouse needs to be usable and consistent regardless the way dependencies evolve.
2. **Run anywhere**: ability to run on different platforms, including cloud based providers with the ability to locate different myHouse services in different places (e.g. myHouse core in Google Cloud, the mysensors gateway in the local network)
3. **Multi-tenancy**: ability to host multiple "houses" within the same myHouse instance with authentication/authorization mechanisms
4. **Refresh project look & feel**: facilitate collaboration and provide more appealing contents

## Robust installation/deployment

The "Robust deployment" theme brings in the requirements to pack dependencies together with the software. Docker (https://www.docker.com/) can solve this problem since the application and all the dependencies are packed together
* This is also simplifying the deployment since the user needs to just pull the image from Docker Hub
* Updates are simplified as well leveraging docker's tags
* Rollbacks are as easy as starting a container
* Docker works fine on Raspberry pi and has no problem with the little resources available (tested)
* Multiple versions of the third parties like redis and rtl_433 can be supported easily

## Run anywhere

Raspberry pi and Orange pi are supported now with existing challenges handled right now by the installation script to identify the platform and install the correct requirements (e.g. GPIO libraries are different). This cannot scale. Additionally if the service is deployed in the cloud, cannot communicate with the components required to be located in the local network (e.g. MySensors gateway, speaker, rtl_433, etc.). The new architecture has to be made of micro-services, interacting through a message bus.
* Docker fits well with micro-services with limited additional overhead
* Micro services can be easily updated, stopped or restarted
* Users can contribute by adding a new "plugin" in the form of a micro service without the need to get into the code too much
* Micro services can be tested in an easier way
* Micro services can potentially scale by adding additional containers
* Docker is architecture dependent (e.g. a x86 image cannot run on ARM and vice versa) but manifests can be used to mitigate this problem
* A lightweight pub/sub message bus (e.g. MQTT) can allow services in different locations to interact
* The message bus helps overcoming any NAT constraint 
* The message bus allows multi-tasking (e.g. a request is sent to the bus and the service goes on) resulting in a more robust architecture and less delays
* MQTT retain and QoS capabilities can be used to increase resiliency

## Multi-tenancy

Multi-tenancy brings in additional requirements and specifically:
* Support for authenticated access
* Support for user privileges
* Support for multi houses

Using a combination of micro-services and a message bus should facilitate addressing those requirements:
* Services have to authenticate against the message bus with MQTT supporting different means of authentication. MQTT supports authentication (username/password, client_prefix, client certificate), confidentiality of data in motion (SSL) and ACLs to restrict visibility over the topics
* Every house should have an ID/passphrase which has to be known by all the services to connect to the message bus

## Refresh project look & feel

Initiative to migrate the project to Guthub to facilitate and encourage collaboration and provide a more appealing website. 

# Analysis

## Micro service architecture
Existing Third-party components:
* mqtt
* redis
* postfix 

Existing Core myHouse components:
* backup
* alerter
*  config
*  db?
*  logger?
*  oracle
*  sensors
*  webserver
*  web-api?
*  notifier
*  scheduler
*  expire

Existing myHouse add-ons:
*  pws
*  audio-out
* audio-in
*  buzzer
*  gsm_call
*  gsm_sms
*  slack-out
*  slack-in
*  smtp
*  sms
*  daily-digest email?

Existing myHouse plugins:
*  ads1x15
*  bluetooth
*  command
*  csv
*  dht
*  ds18b20
*  earthquake
*  gpio-raspberrypi
* gpio-orangepi
*  icloud
*  image
*  messagebridge
*  mqtt
*  mysensors-serial
*  mysensors-ethernet
*  mysensors-mqtt
*  rtl_433
*  system
*  weatherchannel
*  wunderground

First analysis outlines the need to find a balance between having too many micro service and enhanced flexibility. Apparently there is no need to split up myHouse core components in different containers while makes sense for the rest (e.g. output/input components so to allow having those on prem while core runs on cloud and plugins, so to allow on prem/cloud split and support multi tenancy).

The following plugins requires some sort of setup before running:
* gpio (mode, pin pullup, callback)
* messagebridge (serial/port)
*  mqtt (broker)
*  mysensors (serial/port/broker)
* rtl_433 (cmd line)

The following plugins requires some sort of sensor registration:
* gpio (can be avoided)
* messagebridge (filter, strip measure, queue when sleep)
* mqtt (topic to subscribe)
* mysensors (filter, queue when sleep)
* rtl_433 (filter, custom search string)

The following plugins does not require any setup/registration (stateless). Previously global settings for the plugin can be sent upon every request (e.g. api key)
* ads1x15
* bluetooth
* command
* csv
* dht
* ds18b20
* earthquake
* icloud
* image
* system
* weatherchannel
* wunderground

The following plugins can send data out: 
* command
* gpio
* messagebridge
* mqtt
* mysensors

The following plugins need to persist data on disk (this has to be completely avoided): 
* icloud (password)
* mysensors (assigned IDs)

Additionally most of the plugins use the formatter settings. This should be moved into core.

All of the output notification components are already stateless (with the global settings to be sent upon each message).
Input (audio and slack) requires instead setup information. Interaction with the oracle has to be refactored. Dependencies between input and output (e.g. usage of already established connections) has to be further evaluated.

Tasks:
- [X] Determine how to split the different components. For sure former plugins should be isolated in independent containers, core components be split or kept together 
- [ ] Abstract python Class to inherit from
- [ ] Provide a way for the user to overwrite contents into the container at startup (e.g. to add static images for the website)

## Startup
A docker compose file is required to start all the required components:
* If a plugin is not needed, the user can avoid running it (no more "enabled" in the configuration file) by commenting the line
* If a plugin is used but the service is not run, this is not blocking anything (e.g. a message will be published on MQTT but nobody will pick it up)
* A scheduler service should orchestrate the jobs by requesting on MQTT other services to do something (e.g. collect data)

Since the services can be in different locations, the myHouse configuration has to be published on MQTT as well:
* The config microservice reads the config and publish it
* Publishing should have "retain" on so the latest config is always available at any time for services subscribing the topic 
* Each service/plugin needs a very minimum set of information to startup (e.g. gateway ip - MQTT broker, authentication information) and subscribe to a config topic (to be determined if global or per service)
* Configuration changes can be handled without the need to restart any service since the service receive some sort of on_config_changed event

Tasks:
- [X] Test MQTT retain capabilities
- [ ] identify the minimum set of information to connect to MQTT
- [ ] Provide a common set of functions for all the services connecting to the gateway (e.g. on_connect, on_config_receive, on_message_receive). Beware a change of this common core would require a re-build of all the services!
- [X] Evaluate for each service the minimum set of information needed to startup (e.g. wunderground plugin can receive all the data within a request, including api key, lat and lon, gpio plugin need to set pull up so needs this information before hand) and which global information if any is required (e.g. logging level) 
- [ ] Evaluate the use of docker stack

## Configuration

The actual json format is robust (schema is validated) but neither user friendly nor scalable (my config is 10.000 lines long). 

Tasks:
- [ ] Identify a directory structure for splitting the configuration (e.g. splitting the config across different files on the filesystem based on the present json hierarchy e.g. general/gui/section resulting in a number - maybe too many - smaller files easier to read, manage and share)
- [ ] Use a yaml format for better readibility 
- [ ] Find a way to validate yaml format
- [ ] Move the information of the json schema into a more readable format (e.g. configuration manual) 
- [ ] Provide a way to convert the old config format to the new one 
- [X] Determine how to handle multiple tenants/houses (e.g. parent directory with house_id)
- [ ] Evaluate if configuration can happen through the web interface (may be just as simple as a mqtt web editor)

## Security
With multi-tenancy and user authentication the following has to be considered:
* Service authentication against MQTT (simplest is using client id prefix restriction with client id formed by house_id + passphrase).  
* User authentication

Tasks:
- [ ] Determine how the config service can instruct MQTT to authenticate the service (e.g. changing MQTT configuration file, acting as authentication service, etc.)
- [ ] Determine how to support SSL with a simple way to configure it (e.g. ship a default ca.crt)
- [ ] Determine how to split information in the db (e.g. a different db per tenant but how to authenticate the user?)
- [ ] Determine how to set MQTT ACL (static, would require MQTT config to be changed)
- [ ] Determine how to authenticate the user in the web ui (e.g. using Flask login which has session management embedded with username, password and group stored added to myHouse configuration file) 
- [ ] Determine how to enforce authorization (e.g. adding to "module" and "widget" a group attribute to determine if showing it in the ui)

## Communication

Communication must take place only through the message bus. 
* Each service must know in advance which topic to subscribe to
* A global conf/logs topic must be made somehow available
* An api_version string should be a prefix of the topic so to allow different versions communicating through the same bus without interfering
* Some plugins just waits for requests (e.g. wunderground) and do not know anything about the sensors, others requires sensors to be registered at startup (e.g. mysensors, rtl_433). To address in a consistent way
* When requesting an action to a service, the requestor and the recipient have to know how to interact with each other 
* payload for request/response should be structured 
* For the plugins the "measures" data structure currently used by myHouse can be re-used

Tasks:
 - [X] Determine the topic structure (e.g. myHouse/<api_version>/<service_name>/)
 - [X] Determine how to handle pull/push plugin topic's structure
 - [ ] Determine how to handle communication between all the core services
 - [X] Determine how to handle multi-tenancy (e.g. by appending house_id to the topic, passing it as a parameter, etc.)
 - [ ] Determine if any change is required to the web ui (how to communicate with the db, using MQTT websocket? The traditional web api?)
- [X] Determine how core components communicate with the database 
- [ ] Some services (e.g. for using bluetooth speaker) require --net=host. Determine how communication goes with bridged services

## Project migration

The project has to be migrated to GitHub.

Tasks:
 - [X] Create a project on Github
 - [X] Migrate the code
 - [X] Migrate existing tickets and forum topics
- [X] Add new docker repository
- [X] Use github pages for the new website (by adding a dedicated repository)
- [ ] Evaluate if buying a dedicated domain
 - [ ] Provide detailed instructions on how to collaborate
 - [ ] Send announcement of the migration
 - [ ] Update with the new link
 - [ ] Add a placeholder to Sourceforce and shut down the services

## Other potential issues/concerns
- [ ] Weather distribute myHouse only as a docker container or also as a python application
- [ ] How much time does it take to build all those images for multiple architectures
- [X] Multiple configuration files in a complex directory structure could result difficult to understand -> but are simpler to share and
- [X] Since each service requires a minimum set of information to startup, the docker compose file could result too long -> env file can be used
- [X] A raspberry pi could not have enough resources to run so many containers -> noticed no significant overhead when started running multiple containers
- [ ] Going for micro services requires a lot of re-coding but for a simple deployment very little advantages

# Design

## Foundational Principles
* A `module` is defined as functional unit (e.g. alerter, mysensors, etc.)
  * This may live or not in an independent container 
  * Core components are now logically grouped together in `controller` modules
  * What was previously called plugin is now called `service` and has a code structure similar to every other module
* A `scope` is defined as a group of modules. The following scopes are identified: controller, service, input, output 
  * Each module belong to a scope (e.g. alerter belongs to controller, mysensors belongs to service)
* Scope and module names should drive the way both code and potentially configuration files are organized
* Communication between modules takes place through MQTT
  * Allows interaction regardless where the service is located
  * Help with potential NAT issues
  * Allows async communication
* Proposed topic naming convention is `myHouse/<api_version>/<house_id>/<source_scope>/<source_module>/<to_scope>/<to_module>/<command>/[<request>]`
  * `house_id` can help in setting ALCs on the topic based on the username
  * This allows 1:1 communication between modules without overlapping and without knowing if a module exists or not. for 1:n communication, destination can be set to "*"
  * `command` helps distinguishing among different requests in a structured way
* Each module can publish only on its own topic and should subscribe other modules' topics
  * this allows to 1:n communication - e.g. notification sent through different channels published once and different output services subscribing to the notification topic
  * potentially help for setting ACLs if needed
  * E.g. controller/hub request temperature to service/wunderground publishes the request on `myhouse/v1/1/controller/hub/service/wunderground/REQ/sensor_id` and subscribe to `myhouse/v1/+/service/+/controller/hub/#` so to receive responses from all the plugins (wunderground had subscribed `myhouse/v1/+/controller/hub/service/wunderground/#` and will publish on `myhouse/v1/1/service/wunderground/controller/hub/REQ/sensor_id`)
* controller has zero knowledge about the services and their names, it just subscribes to the output of any service
  * This is big, allows adding a new service without any change to core code
  * Any device already using MQTT does not require a service anymore (e.g. the former generic mqtt plugin, the mysensors mqtt gateway and even smart devices like sonoff can connect without any specific service, the user just has to map the topic into the configuration) 
* Services have zero knowledge about the sensors configured in myHouse
  * No more registration required for push plugins, all the information have to be pushed to MQTT
  * controller/hub will be responsible for mapping the measure if there is a match for the topic in the configuration file
* Any module should inherit from a myHouse Module class taking care of the most common routines so that can be either run in the container or as a thread
  * Which modules are running which node is defined through environment variable listing all the modules to run on that container and starting all the threads. This could be a game changer since does not require different images for each module but the same image can run an arbitrary number of myHouse components!
* Each module has a default name which can be customized (aliasing) before running it through environment variables. This is especially useful for services not in the controller scope:
  * If there are multiple modules with the same name, the request is executed multiple times (e.g. attaching multiple speakers)
  * If the there are different names for the same module, each one behaves like an instance with its own configuration (e.g. multiple mysensors gateways)
  * core has no knowledge of the name of the modules, configuration drives it (e.g. topic to subscribe)
* Each module should publish basic statistics about its presence to facilitate service discovery and troubleshooting as well as logs
* Each module has no knowledge about its configuration
  * subscribes to e.g. `myhouse/v1/1/controller/config/<scope>/<module_name>/CONF` and does not start executing until a valid configuration is received
  * Allows to easily change configuration at runtime
  * A very minimum set of information is required to startup (e.g. gateway ip - MQTT broker, authentication information) which can be passed as environment variables
  * Allows a service requiring a bootstrap configuration to subscribe its own configuration topic
  * MQTT retain capability to be used to make the configuration always available regardless the order modules start
* Because of the zero knowledge principle, both request and response payload on MQTT need a well defined structure especially when communicating with a service. This is provided by a Message class which facilitate the communication and enforce the data structure
  * Response can be a JSON containing minimum the value. Can include a timestamp. If an array as to be returned multiple messages have to be published
* Plugins supporting output (e.g. mysensors, gpio, etc.) should subscribe at least to the `myHouse/v1/<house_id>/controller/alerter/<scope>/<module_name>` and `myHouse/v1/<house_id>/controller/webserver/<scope>/<module_name>` topics so to intercept output requests
* The only service which can access the database will be controller/db. Queries have to be submitted in the way services communicates, e.g. through MQTT 
* Services cannot have local storage or db access
* Former pull plugins were using poll/parse and caching the result of poll in redis (to avoid calling the same action multiple times like an external API). The same behaviour can be achieved with a Cache class (persistence in memory) 
* Formatter has to take place into controller

## Configuration

The dummy controller/config service just reads out the configuration files from the filesystem and publishes them on MQTT with the same structure 
  * subdirectories make up the topic structure
  * configuration files are in a YAML format
  * files beginning with dot (.) or without a .yml extension are ignored (allow to easily disable e.g. a rule or a sensor)
  * filename will be the last part of the topic, with the extension removed
  * Configuration is published under a CONF command. This prevents conflicts with e.g. controller/logger
  * Common configuration settings reside in the root of the `conf` directory
  * Whenever possible settings of each module should be in a hierarchy similar to the code structure. E.g. configuration of controller/alerter stored into `conf/controller/alerter.yml`
  * Multi-language is no more supported since not very useful and increasing complexity of the configuration file. The display_name data structure whenever used is now replaced by `name` (string). 

## Sensors
Settings of each sensor live in independent files under the `conf/sensors` directory (mapping with code structure revealed unrealistic). 
  * There is no more the concept of what was previously called module or group
  * Sensor files can be organized in subdirectories if the user likes it (will be reflect in the topic structure and will act as sensor_id) but this is not enforced
  * To simplify the configuration, each sensor has a `data_type`. This defines how to calculate hourly/daily statistics and retention policies. The following data types ara available:
    * `timeseries`: series of data points indexed in time order (e.g. temperatures registered regularly). Average, min and max values are automatically calculated for each hour (avg, min, max of the values) and day (avg, min and max of the hourly averages). Values and hourly summaries are retained for 5 days, daily summaries are kept forever.
    * `single_value`: sensor intended to store a single value only (e.g. value of a switch, a target temperature to reach, etc.). The latest value only is retained  
  * each sensor has a `data_format` which instruct on how to normalize the values and which suffix to add
  * each sensor can map to a `service`, configured through `configuration`, this is useful for connecting to a service. If `schedule` is defined, the provided request will be periodically sent to the specified service and the service response will be mapped back to the sensor once arrived (like old pull plugin). Without a schedule, responses will be still mapped back (like old push plugin which does not require to be polled for reporting a measure) 
  * `schedule` takes any APScheduler settings, this is super flexible and allows the user to user interval, cron, etc. scheduling criteria
  * series_id from the old configuration is moved in the UI configuration

## Rules
Settings of each rule live in independent files under the `conf/rules` directory (mapping with code structure revealed unrealistic). 
  * Rules files can be organized in subdirectories if the user likes it (will be reflect in the topic structure and will act as rule_id) 
  * `schedule` takes any APScheduler settings, this is super flexible and allows the user to user interval, cron, etc. scheduling criteria
  * the rule trigger if all the specified `conditions` evaluate to true
  * Conditions are comparison of `constants` and `variables` (whose data is coming from a sensor)
  * If just the sensor_id is referenced in the variable definition the most recent value will be returned (simplifying dramatically the syntax compared to previous version).  sensor_id can be prefixed with one of DISTANCE, TIMESTAMP, ELAPSED, COUNT which will transform the value before returning it (e.g. returning the elapsed time in minute since the value's timestamp). Accessing values in random position is also allowed by specifying negative positioning with -1 being the latest. E.g. `-2,-1 sensor_id` will return the last two values
  * `actions` is a list of messages to be sent to MQTT in the format `<command> <recipient> <request> <value>`. To e.g. set a value to a sensor `SET controller/hub sensor_id 1`, to trigger another rule `RUN controller/alerter lights_on`, to "run" a sensor (e.g. like as it had a schedule configured) `RUN controller/hub sensor_id`

## Web UI
To allow unprecedented interactivity with the backend, reuse existing logic and avoid to develop a complex proxy component, the UI will interact with the other components like all the other services, e.g. through MQTT via websocket. This entirely removed the need of a backend and the entire interface can run on a static html file (provided it can connect to the mqtt broker)
  * The left-side menu is defined in `conf/webui/menu.yml` and list the sections and items of the menu, mapping them to page_id and icon to use 
  * Pages are defined in individual files in `conf/webui/pages` and named as the page_id. Each file contains the layout of the page with rows and columns and for each entry a reference to a widget_id which will be added to that location. Size of the widget is also specified (between 1 and 12)
  * Widgets are defined in individual files under the `conf/webui/widgets` directory so can be reused across the interface. 
  * To simplify the configuration, each widget has a type which will define both layout and basic functionalities. The following types are available:
    * `timeseries_summary`: combine the latest value of the first sensor with a chart presenting minimum/maximum values for today and yesterday of all the sensors. Requires a sensor with timeseries data_type 
    * `timeseries_timeline`: chart presenting a representation in a timeline of the values of a set of configured sensors. Hourly or daily measures can be presented, controlled by the `group_by` setting. Requires a sensor with timeseries data_type 
    * `timeseries_min_max`: chart showing with minimum/maximum values for each period (hour/day). Requires a sensor with timeseries data_type 
    * `timeseries_current`: box showing the latest value of a timeseries and when it was registered. Requires a sensor with timeseries data_type 
    * `status`: for sensors storing a single, binary value shows a box with the current status (ON/OFF). Requires a sensor with single_value data_type 
    * `control`: for sensors storing a single, binary value shows a box for setting the value of this sensor. Requires a sensor with single_value data_type. An optional `actions` array can be specified (similar to the rule's setting) for performing additional actions (e.g. interacting with a plugin)
  * Clicking on an item of the menu will set the hashtag which will cause the given page to be loaded (meaning topic is subscribed, configuration is received, widget boxes are designed on the page). Each widget is then loaded (again, topic is subscribed to get the configuration) and based on the widget's type, requested content is placed on the column and db is queried for each required sensor's data. When the data arrives, this is eventually added to the widget. When changing page, all previously subscribed topic are unsubscribed and the new page is loaded (by subscribing to its topic)
  * Given the stateless nature of the communication and the number of async communication taking place, an artificial session_id is generated when communicating to the db. The db will then copied back the session_id in its response to the service which now knows where the place information into.
  * When the configuration is changed, the UI automatically updates without a refresh since had subscribed to the relevant topics.

## Authentication/Authorization
Each module connecting to MQTT has to know at least the gateway location and optionally how to authenticate against it. Since most of the authentication/authorization logic lives outside myHouse (despite there could be a scenario where the mqtt broker runs within the same container of myHouse, this cannot be a requirement) the following is taken into consideration:  
* MQTT allows a number of options for both authentication (username/password, certificated based, client_id prefix), authorization (ACL for subscribing/publishing on topics) and communication security (SSL)
* Default should be no authentication and full access to everything so to convey the most common use case (user has deployed myHouse on prem and anonymous access is fine since within his closed network)
* The way to go is with each module authenticating against MQTT using the house_id as username and an optional password:
  * They all share the same credentials (his is also true for the webui) to allow ease of use but still maximum isolation between houses
  * For an open MQTT broker with no restrictions, authentication works in the same way (username/password is not enforced by the broker)
  * An admin interested in hosting multiple houses has to configure a new user in MQTT only once when a new house is added
  * An admin interested in isolating multiple houses running on the same broker can just enforce an ACL with `pattern readwrite myHouse/v1/%u/#`
* This approach allows potentially to have two layers of authentication, one to authenticate the module to get access to the house information and another to authenticate users within the same house:
  * This avoids creating a new MQTT user for every new user in the house since myHouse has no access to MQTT configuration
  * Decoupling this can allow a step by step implementation
  * Could allow implementing this additional capability within myHouse and give myHouse admin users complete control over their user base, setting/resetting passwords etc. Despite users' security is enforced only at the application layer, this is still only related to the isolated house
* The webui should have a reasonable default behaviour and falling back to a login page if needed:
  * UI first tries to connect to the MQTT broker residing locally without authentication.
  * If it fails (broker elsewhere? username/password required?) shows up a login page requesting the user gateway hostname, port, house_id, house password and, optionally username and password. 

## Multi-Tenancy
Having the ability to run multiple houses is key and differentiating. Target scenario would be a service provider hosting myHouse for multiple customers. In such a scenario, despite some modules might be seen as common to multiple houses (e.g. controller modules, some services like weather services, etc.) the following approach will be used:
* Every house runs in an isolated environment and no myHouse components are shared among multiple houses since this scenario would have introduced a number of issues and restrictions:
  * Code complexity since every controller service should keep a map between the house and its entire runtime environment and challenges in distinguishing between shared modules and house-dedicated modules in the communication 
  * When restarting a component all the houses could suffer a downtime (e.g. restarting controller/config would cause all the configuration to be reloaded)
  * Need for managing entitlements for every house (e.g. how to make available to a given house only a portion of the services or measure how much resources a house is using - useful in a consumption-based scenario)
  * Debug and troubleshoot (how to understand which house is causing an eccessive load on a shared service)
  * Taking care of House specific configurations (e.g. timezone specific settings which affects the scheduler and the information stored into the database)
  * Scalability (e.g. how to scale a shared service with all the houses having the same resources available)
  * Using different versions and configurations (what if a house requires a specific controller's configuration or even running a different version of the controller)
  * Authentication/authorization (how to really prevent users to query other houses' data when running on a shared environment)
  * Against the micro-services approach
* Uo to the admin if running all the modules of each house in the same process/container or distributing them among different processes/containers/hosts. This also ensure unlimited scalability. Most common scenario would likely be a container per each house running all the modules. Since running as threads every module can now be stopped/restarted at runtime
* Ideally every house should use a different redis database. Theoretically they could share the same by adding house_id as an additional key in the database but this could cause issues when e.g. renaming the house. To be further evaluated
* The configuration directory contains files for the single house and has no reference to the house_id. In a multi tenancy environment, a different directory is passed to the module through the MYHOUSE_CONF variable. Same approach when running each house in a different container
* When hosting multiple houses and if willing to provide a shared configuration for the controller, admins can use symbolic links or docker mounts to achieve this without the need to replicate the configuration 
* The only component which has to be shared among all the houses is the webserver. To evaluate how to achieve this. An option could even be to move the webui in a completely different repo and run it as an isolated service (there is no logic there, just static files)