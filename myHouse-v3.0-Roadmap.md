This is a summary of the myHouse roadmap and the new architecture, starting from the requirements and a high level design of the components. The content below is going to be updated as the discussion/development evolves.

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
* A `service` is defined as functional unit (e.g. alerter, mysensors, etc.)
  * This may live or not in an independent container 
  * Each plugin is a service as well as each core components
* A `scope` is defined as a group of services. The following scopes are identified: core, plugins, input, output 
  * Each service belong to a scope (e.g. alerter belongs to core, mysensors belongs to plugins)
* Scope and service names should drive the way both code and potentially configuration files are organized
* Communication between services takes place through MQTT
  * Allows interaction regardless where the service is located
  * Help with potential NAT issues
  * Allows async communication
* Proposed topic naming convention is `myHouse/<api_version>/<house_id>/<source_scope>/<source_service>/<to_scope>/<to_service>/<command>/[<request>]`
  * `house_id` can come either from a request (e.g. wunderground serving multiple house) or from the service configuration
  * `house_id` can help in setting ALCs on the topic based on the username
  * This allows 1:1 communication between services without overlapping and without knowing if a service exists or not. for 1:n communication, destination can be set to "*"
  * `command` helps distinguishing among different requests in a structured way
* Each service can publish only on its own topic and should subscribe other services' topics
  * this allows to 1:n communication - e.g. notification sent through different channels published once and different output services subscribing to the notification topic
  * potentially help for setting ACLs if needed
  * E.g. core/sensors request temperature to plugins/wunderground publishes the request on `myhouse/v1/1/core/sensors/plugin/wunderground/REQ/temperature/Paris` and subscribe to `myhouse/v1/+/plugins/+/core/sensors/#` so to receive responses from all the plugins (wunderground had subscribed `myhouse/v1/+/core/sensors/plugin/wunderground/#` and will publish on `myhouse/v1/1/plugins/wunderground/core/sensors/REQ/temperature/Paris`)
* core has zero knowledge about the plugins and their names, it just subscribes to the output of any plugin whose "sensors" is the recipient
  * This is big, allows adding a new plugin without any change to core code
  * Simplify each sensor configuration of the plugin which will be the same for all and in the format of the topic to map. E.g. sensor configuration is just `plugin/wunderground` `temperature/Paris` which will be both used for the request (`myhouse/v1/1/core/sensors/plugin/wunderground/REQ/temperature/Paris`) and for mapping it back (response will be on `myhouse/v1/1/plugins/wunderground/core/sensors/REQ/temperature/Paris`)
  * Any device already using MQTT does not require a plugin anymore (e.g. the former generic mqtt plugin, the mysensors mqtt gateway and even smart devices like sonoff can connect without any specific plugin, the user just has to map the topic into the configuration) 
* Plugins have zero knowledge about the sensors configured in myHouse
  * No more registration required for push plugins, all the information have to be pushed to MQTT
  * core/sensors will be responsible for mapping the measure if there is a match for the topic in the configuration file
* A service can serve one or multiple houses
  * Only difference is if subscribing to a specific `house_id` or to the wildcard `+`
  * Some services (e.g. wunderground) can serve multiple houses, others like mysensors is tied to a single house
* Any service should inherit from a myHouse Service class taking care of the most common routines so that can be either run in the container or as a thread
  * Which services are running which node is defined through environment variable listing all the service to run on that container and starting all the threads. This could be a game changer since does not require different images for each plugin but the same image can run an arbitrary number of myHouse components!
* Each service has a default name which can be customized (aliasing) before running it through environment variables. This is especially useful for services not in the core scope:
  * If there are multiple services with the same name, the request is executed multiple times (e.g. attaching multiple speakers)
  * If the there are different names for the same service, each one behaves like an instance with its own configuration (e.g. multiple mysensors gateways)
  * core has no knowledge of the name of the services, configuration drives it (e.g. topic to subscribe)
* Each service should publish basic statistics about its presence to facilitate service discovery and troubleshooting as well as logs
  * _ISSUE_: This is not necessarily linked to the house_id which can break up the principles above
* Each service has no knowledge about its configuration
  * subscribes to e.g. `myhouse/v1/1/core/config/<scope>/<service_name>/CONF` and does not start executing until a valid configuration is received
  * Allows to easily change configuration at runtime
  * A very minimum set of information is required to startup (e.g. gateway ip - MQTT broker, authentication information) which can be passed as environment variables
  * Allows a service requiring a bootstrap configuration to subscribe its own configuration topic
  * Isolate configuration of multiple houses
  * MQTT retain capability to be used to make the configuration always available regardless the order services start
  * _ISSUE_: the web ui should do the same and dynamically subscribe to subtree of the configuration topic to build the UI layout. This requires access to MQTT (websocket) in addition to the REST backend
  * _ISSUE_: to evaluate how to map arrays in the existing configuration file when the order matters like the UI layout (e.g. by adding a progressive number before the widget id)
  * _ISSUE_: in the current configuration not all the settings reside on the leaf (e.g. each module has module name, digest, etc.).
* Because of the zero knowledge principle, both request and response payload on MQTT need a well defined structure especially when communicating with a plugin. This is provided by a Message class which facilitate the communication and enforce the data structure
  * Response can be a JSON containing minimum the value. Can include a timestamp. If an array as to be returned multiple messages have to be published
* MQTT naming convention of the `<request>` element should take into consideration:
  * Ability to map back a single sensor, it is like having all the sensor's plugin settings chained together (e.g. for messagebridge `PA/TEMP`, for mysensors `1/2/SET/V_TRIPPED`, for rtl_433 `Generic Sensor/TemperatureC`)
  * Everything which may change among requests goes into the payload
* Plugins supporting output (e.g. mysensors, gpio, etc.) should subscribe at least to the `myHouse/v1/<house_id>/core/alerter/<scope>/<service_name>` and `myHouse/v1/<house_id>/core/webserver/<scope>/<service_name>` topics so to intercept output requests
* The only service which can access the database will be core/db. Queries have to be submitted in the way services communicates, e.g. through MQTT 
* Plugins cannot have local storage or db access
* Pull plugins were using poll/parse and caching the result of poll in redis (to avoid calling the same action multiple times like an external API). The same behaviour can be achieved with a Cache class (persistence in memory) 
* Formatter has to take place into core

## Configuration

The dummy core/config service just reads out the configuration files from the filesystem and publishes them on MQTT with the same structure 
  * subdirectories make up the topic structure
  * configuration files are in a YAML format
  * files beginning with dot (.) or without a .yml extension are ignored (allow to easily disable e.g. a rule or a sensor)
  * filename will be the last part of the topic, with the extension removed
  * Configuration is published under a CONF command. This prevents conflicts with e.g. core/logger
  * Common configuration settings reside in the root of the `conf` directory
  * Whenever possible settings of each service should be in a hierarchy similar to the code structure. E.g. configuration of core/sensors stored into `conf/core/sensors.yml`
  * Multi-language is no more supported since not very useful and increasing complexity of the configuration file. The display_name data structure whenever used is now replaced by `name` (string). 

## Sensors
Settings of each sensor live in independent files under the `conf/sensors` directory (mapping with code structure revealed unrealistic). 
  * There is no more the concept of module or group
  * Sensor files can be organized in subdirectories if the user likes it (will be reflect in the topic structure and will act as sensor_id) 
  * To simplify the configuration, each sensor has a `data_type`. This defines how to calculate hourly/daily statistics and retention policies (e.g. timeseries, single value, etc.)
  * each sensor has a `data_format` which instruct on how to normalize the values and which suffix to add
  * each sensor can map to a `service_name` and `service_request`, this is useful for connecting to a plugin. If `schedule` is defined, the provided request will be periodically sent to the specified service and the service response will be mapped back to the sensor once arrived (pull plugin). Without a schedule, responses will be still mapped back (push plugin which does not require to be polled for reporting a measure) 
  * `schedule` takes any APScheduler settings, this is super flexible and allows the user to user interval, cron, etc. scheduling criteria
  * series_id from the old configuration will be moved in the UI configuration

## Rules
Settings of each rule live in independent files under the `conf/rules` directory (mapping with code structure revealed unrealistic). 
  * Rules files can be organized in subdirectories if the user likes it (will be reflect in the topic structure and will act as rule_id) 
  * `schedule` takes any APScheduler settings, this is super flexible and allows the user to user interval, cron, etc. scheduling criteria
  * the rule trigger if all the specified `conditions` evaluate to true
  * Conditions are comparison of `constants` and `variables` (whose data is coming from a sensor)
  * If just the sensor_id is referenced in the variable definition the most recent value will be returned (simplifying dramatically the syntax compared to previous version).  sensor_id can be prefixed with one of DISTANCE, TIMESTAMP, ELAPSED, COUNT which will transform the value before returning it (e.g. returning the elapsed time in minute since the value's timestamp). Accessing values in random position is also allowed by specifying negative positioning with -1 being the latest. E.g. `-2,-1 sensor_id` will return the last two values
  * `actions` is a list of messages to be sent to MQTT in the format `<command> <recipient> <request> <value>`. To e.g. set a value to a sensor `SET core/sensors sensor_id 1`, to send a value through a plugin, `SEND plugin/gpio 22 1` (the latter doesn't need to be defined as a sensor anymore), to trigger another rule `RUN core/alerter lights_on`, to "run" a sensor (e.g. like as it had a schedule configured) `RUN core/sensors sensor_id`

## Web UI
  * To allow unprecedented interactivity with the backend, reuse existing logic and avoid to develop a complex proxy component, the UI will interact with the other components like all the other services, e.g. through MQTT via websocket. This entirely removed the need of a backend and the entire interface can run on a static html file (provided it can connect to the mqtt broker)
  * Settings of each widget live in independent files under the `conf/widgets` directory so can be reused across the interface
  * Widget files can be organized in subdirectories if the user likes it (will be reflect in the topic structure and will act as rule_id)
  * Since the UI doesn't know how many widgets are there, a layout configuration file is needed mapping relationships between the different widgets their sizes, title. This file also contains the hierarchy of the former "section" and "modules". Once the user requests a specific page, the UI builds the associated widgets
  * To simplify the configuration, new widgets will have a type (e.g. timeseries_summary, timeseries_timeline, actuator, etc.). Each type (defined in a configuration file the user doesn't need to access) will be like the old "layout" settings so combining different information to build the entire widget. This also includes the old series_id configuration