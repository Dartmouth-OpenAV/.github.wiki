# Overview
OpenAV uses a web based architecture. All devices in an OpenAV system communicate via HTTP to an Orchestrator which acts as a server. The user interface is a web app which also communicates via HTTP and JSON to an Orchestrator. At Dartmouth we host our OpenAV stack on Raspberry Pis, but any of the components can be hosted on any platform.

<img width="786" alt="architecture_overview" src="https://github.com/user-attachments/assets/e6439b4d-b541-4161-9866-c2479235e127" />



# Core Components
## Microservices

A “microservice” in OpenAV is an API for controlling a particular hardware device type. All communication to hardware in an OpenAV system is done through microservices. Some microservices are specific to a particular vendor (e.g. Sony Bravia FPD or Global Cache relay) while others use multi-vendor protocols (e.g. PJlink projector camera control, VISCA camera control).

AV devices use a variety of protocols, most of which evolved from RS232-style communications – some implement REST APIs, but even those are varied and sometimes odd (e.g all HTTP requests use POST) – so each brand/device that needs to be supported requires new custom code, which piles up quickly.  The microservice pattern allows us to modularize this custom code so that the Orchestrator and frontend can remain hardware agnostic.

Each microservice manages the details of communicating with a particular device type, providing a consistent, RESTful interface for the Orchestrator (or other clients).

Example GET request to the PJLink microservice:

```
curl --location 'ghcr.io/dartmouth-openav/microservice-pjlink:production_raspi64:<user>@test-projector.openav.dartmouth.edu/power'
```

Example PUT request to the PJLink microservice:

```
curl --location --request PUT ‘ghcr.io/dartmouth-openav/microservice-pjlink:production_raspi64:<user>@test-projector.openav.dartmouth.edu/power' 
--header 'Content-Type: text/plain' 
--data '"off"'
```

Microservices are written in Go and run in Docker containers. They are based on a shared framework which provides much of the API and caching capabilities to reduce coding required to make a microservice for a new device.



## Orchestrator

We call the web server backend of our control system the "orchestrator".  It has multiple responsibilities:

* Fetch configs from GitHub and start any microservices invoked in the config (if not already running to support a different system)
* Query microservices for state and communicate that state (via JSON) to frontend clients
* Cache device state so it can promptly provide frequent updates to the frontend
* Listen for updates from frontend clients and make calls to microservices (to control hardware)
* Log state and errors to external systems (e.g. Splunk and Slack)
* Check periodically for any microservice and/or config updates that may be available from GitHub

The Orchestrator is a PHP/Apache server which we also run in a Docker container.


## Frontend web app

The user interface for OpenAV systems is a standard web app that can run in any browser. The frontend app fetches config JSON from the Orchestrator and renders a GUI for the system on the fly (client side), based on the config. It polls the Orchestrator every five seconds for state updates, and sends an HTTP PUT request when a user takes an action.

Like the other core components of OpenAV, the frontend runs in a Docker container. 



# Config Driven

Each OpenAV system has a JSON config file, which we currently store in GitHub. The config defines everything the frontend needs to render a GUI, and what microservice/device requests each GUI element should control. We also specify all the system hardware in the config, for use in monitoring and automations.

When a frontend client loads, it requests its JSON configuration from an Orchestrator. The Orchestrator pulls the system’s config files from the config repo, interprets the microservice calls (see Configuring microservices) and converts them into values representing the state of each device. Then it sends the updated JSON to the frontend, which renders the view and reflects the state of the devices.

When an end user touches a control on the GUI, the frontend sends the Orchestrator a snippet of the config JSON to identify which control was pressed (so the Orchestrator knows which microservices to call) and an updated value to set the device to.
 


# Resilience

## Failover
The frontend implements "failover" by having a list of alternate orchestrators it can temporarily move to in the case of its native orchestrator being unavailable.  When in failover mode, the frontend checks periodically to see if it can fail back to its native orchestrator. This adds significant resilience and works great when we update rooms because there is essentially never any downtime. 

Since the orchestrator reads system state from GitHub for each different system on demand, it is agnostic to what system(s) it is controlling.  This means we can have a single orchestrator control multiple systems (e.g. all student stations plus the main system in an active learning room).

An orchestrator can support any number of browsers controlling the same system.

A "hardware section" in the config files provides information about devices, and we use MAC addresses to find the PoE ports to switch when power-cycling a particular device (which can often fix a problem without having to reboot the whole system) and to detect rogue MAC addresses that aren't in the config.