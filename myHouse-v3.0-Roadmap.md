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

# Proposed Architecture

## Components
Third-party components which can run in independent containers:
* mqtt
* redis
* postfix 

Core myHouse components which can run in independent containers:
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

myHouse add-ons  which can run in independent containers:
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

myHouse plugins which can run in independent containers:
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

Tasks:
- [ ] Determine how to split the different components. For sure former plugins should be isolated in independent containers, core components be split or kept together 
- [ ] Docker compose example file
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
- [ ] Evaluate for each service the minimum set of information needed to startup (e.g. wunderground plugin can receive all the data within a request, including api key, lat and lon, gpio plugin need to set pull up so needs this information before hand) and which global information if any is required (e.g. logging level) 

## Configuration

The actual json format is robust (schema is validated) but neither user friendly nor scalable (my config is 10.000 lines long). 

Tasks:
- [ ] Identify a directory structure for splitting the configuration (e.g. splitting the config across different files on the filesystem based on the present json hierarchy e.g. general/gui/section resulting in a number - maybe too many - smaller files easier to read, manage and share)
- [ ] Use a yaml format for better readibility 
- [ ] Find a way to validate yaml format
- [ ] Move the information of the json schema into a more readable format (e.g. configuration manual) 
- [ ] Provide a way to convert the old config format to the new one 
- [ ] Determine how to handle multiple tenants/houses (e.g. parent directory with house_id)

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
* Some plugins just waits for requests (e.g. wunderground) and do not know anything about the sensors, others requires sensors to be registered at startup (e.g. mysensors, rtl_433). Two options: a dummy service which does not filter anything or a way for sensors to be registered through a dedicated topic (preferred). 
* When requesting an action to a service, the requestor has to specify in the payload also the topic to respond to (dummy service)
* payload for request/response can be structured in a json format
* For the plugins the "measures" data structure currently used by myHouse can be re-used

Tasks:
 - [ ] Determine the topic structure (e.g. myHouse/<api_version>/<service_name>/)
 - [ ] Determine how to handle pull/push plugin topic's structure
 - [ ] Determine how to handle communication between all the core services
 - [ ] Determine how to handle multi-tenancy (e.g. by appending house_id to the topic, passing it as a parameter, etc.)
 - [ ] Determine if any change is required to the web ui (how to communicate with the db, using MQTT websocket? The traditional web api?)
- [ ] Determine how core components communicate with the database (ideally through MQTT but what if multiple subsequent queries are required)
- [ ] Some services (e.g. for using bluetooth speaker) require --net=host. Determine how communication goes with bridged services

# Project migration

The project is being migrated to GitHub.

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

# Analysis

## Micro service architecture
First analysis outlines the need to find a balance between having too many micro service and enhanced flexibility. Apparently there is no need to split up myHouse core components in different containers while makes sense for the rest (e.g. output/input components so to allow having those on prem while core runs on cloud and plugins, so to allow on prem/cloud split and support multi tenancy).

### Dependencies analysis
The following plugins requires some sort of setup before running. Can be received on MQTT on a setup topic (those would need to know the house id to subscribe the right topic):
* gpio (mode, pin pullup, callback)
* messagebridge (serial/port)
*  mqtt (broker)
*  mysensors (serial/port/broker)
* rtl_433 (cmd line)

The following plugins requires some sort of sensor registration. Can be either kept as it is or they can push everything into MQTT and core applies the filter:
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

### Implementation

Kind of a base docker image for implementing a plugin seems to be necessary so to hide complexity of MQTT communication and allow easier implementation of new plugins. To evaluate if the plugin code can be generated out of a python Class so that can be either run in the container or as a thread within core. To explore the possibility of providing some sort of abstract class.

# Open issues/concerns
- [ ] Weather distribute myHouse only as a docker container or also as a python application
- [ ] How much time does it take to build all those images for multiple architectures
- [ ] Multiple configuration files in a complex directory structure could result difficult to understand
- [ ] Since each service requires a minimum set of information to startup, the docker compose file could result too long (env variables could help)
- [ ] A raspberry pi could not have enough resources to run so many containers
- [ ] Going for micro services requires a lot of re-coding but for a simple deployment very little advantages