## Overview
Microservices are specialized web servers designed to control specific device types. They manage the sending and receiving of information to and from devices and relay that data back to the orchestrator. Some microservices are tailored to particular brands like Sony Bravia TVs, while others support devices using standard protocols like PJLink for projectors or VISCA over IP for cameras. Our latest microservices are built on a shared framework using Golang, ensuring consistency and simplifying replication whether the devices communicate via TCP, UDP, Telnet, or HTTP.

Each microservice runs in a Docker container and can manage multiple devices simultaneously. Commands are processed through a function stack, with options to either queue all new commands, replace pending ones, or ignore new commands if one is already in progress. Responses are also cached so that if the same query is sent, the last known value can be returned quickly while the microservice reaches out to the device to get the latest information. After a query is requested, the microservice repeats it every minute to keep its data up to date.

We chose to implement one microservice per device type, rather than a single, large service managing multiple device types. This design ensures that issues with one microservice don’t impact others, allowing for independent operation. It also simplifies development by enabling updates to individual services without affecting the rest, while the shared framework provides the consistency of a unified service.

## File Structure
### microservice.go

Microservice.go contains the high-level details of a microservice, including the communication port and available endpoints for GET and SET requests, along with their required parameters. 

### driver.go

The driver.go file defines the specifics of device communication. Here, command strings are formatted and device responses are interpreted. This file is the primary focus when creating or updating a microservice, as it allows customization for each device type while leveraging functions from the framework for error handling and communication.

### microservice_framework.go

Our latest microservices share a microservice_framework.go file that contains all of the logic for communicating over the network, managing a function stack with commands and queries being sent to devices, and handling errors. While individual services may use different ports or protocols, their underlying functionality remains consistent. The framework is housed in a separate repository and included as a submodule in each microservice repo, allowing updates to be easily propagated across services.

The shared framework simplifies microservice development by eliminating repetitive code and standardizing behavior across all services. By centralizing updates in a single repository, developers can apply changes universally without modifying each individual service. This approach streamlines the creation of new microservices, allowing developers to focus on device-specific logic while the core functionality remains consistent and reliable across all implementations.