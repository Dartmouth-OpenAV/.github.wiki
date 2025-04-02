OpenAV is an audiovisual control system developed at [Dartmouth College](https://www.dartmouth.edu/). The project began in 2019 and features a graphical touch interface for managing AV equipment in classrooms, conference rooms, and huddle spaces. The system supports a wide range of AV devices, including projectors, flat panel displays, video switchers, projection screens, DSPs, microphones, speakers, and cameras. Integrated Zoom Rooms provide seamless video conferencing, while additional solutions include Lecture Capture for room recording and a conference room scheduler for displaying room availability.  OpenAV allows use of best of breed network-controllable devices in each category, completely avoids lock-in to proprietary control systems, and enables independence from AV integrators.

As of March 2025, Dartmouth has about 165 production systems using OpenAV, and we are actively seeking collaborators at other institutions.

Taking an IT-driven approach to AV, OpenAV uses JSON configuration files to manage system setups. Each component is a Docker image, and they talk to each other via REST APIs. The control GUI uses standard HTML, CSS, and JavaScript. Whenever possible, we utilize Ethernet for device control and power (PoE). The project also includes a web-based dashboard for system monitoring.

Below is a brief overview of the OpenAV system. For more details, visit the dedicated wiki pages in the sidebar.

# Architecture
![OpenAV Architecture Image](https://github.com/user-attachments/assets/c3588507-00ff-4ee2-b6e1-6255d0432b6f)

# Core Components
### Orchestrator
The orchestrator is a web server that manages and communicates with the microservices required to operate an OpenAV system. At Dartmouth, each system has a dedicated orchestrator running on a Raspberry Pi, along with the requisite microservices. Notably, the orchestrator does not need to be located on-site and one orchestrator can manage multiple rooms at once.
### Microservices
Microservices are specialized web servers that correspond to specific device types. While some microservices may be tailored to a particular brand, others can accommodate any device utilizing protocols such as PJLink or VISCA over IP. These microservices manage the sending and receiving of information to and from devices. Our latest microservices share a common framework, ensuring consistency and ease of replication.
### Room Configuration Files
Configuration files define the user interface for a system and provide information about the room that can be used throughout the OpenAV system. They contain details like which buttons are on the screen, what those buttons do, which hardware devices are in the room, data for monitoring, and more.
### Graphical User Interface (GUI)
The GUI utilizes data from the room's configuration file to display relevant information and control options. It processes user inputs and sends corresponding commands to the orchestrator. Changes made through the GUI are reflected in real-time, and the interface checks the room's status every five seconds to update any externally made changes.

# Benefits
### Cheaper to install, maintain, and upgrade
* More affordable hardware can be used as long as it communicates over the network.
* Software fixes can be done by our IT team instead of hiring an outside integrator.
* Hardware components can be replaced individually, avoiding the costs of a complete system overhaul.
### Flexible
* Compatible with a range of hardware brands, provided they support the same protocols.
* Easily develop new microservices for different device types or brands.
* Customize room configurations to fit your needs, from a simple display and HDMI setup to complex arrangements with multiple displays, sources, microphones, and cameras.
* Update a room's GUI quickly and easily.
* Deploy software updates across all rooms simultaneously on your preferred schedule.
### Resilient
* A built-in failover process ensures that if one orchestrator goes offline, others can maintain system operation.
* In case of a widespread network outage, orchestrators connected to the same switch as their devices can still communicate with them over the local network.
### Simple
* The user interface combines controls for multiple systems into one easy to understand interface.
* Duplicating rooms requires minimal configuration changes.
### Interoperable
* Integrations can be made to display, analyze, or use the data from your rooms.
* We have existing integrations for a dashboard, monitoring, room scheduling, and lecture capture for example.

## Integration With Other Features

We have features that aren't really part of OpenAV controls, but are deeply integrated with OpenAV systems.

### Dashboard
* A custom React webpage that consolidates information about all of our rooms, displays errors, and allows us to take quick actions like powercycle a device or a room's orchestrator.

### Room schedule displays
* Display room reservation information along with "Recording" and "In Zoom" indicators on a tablet outside of a room.

### Class recording
* Use an RTSP video streaming device and RTSP-capable cameras for a recording server to capture video streams and send them for multi-stream viewing on Panopto.
* Uses our access to the room reservation information to automatically start and stop class recordings and know where to put the recordings in Panopto/Canvas.

# Collaborate
If you would like to test, adopt, or contribute to OpenAV, please reach out to us at openav@thayer.dartmouth.edu. We're happy to answer any questions you may have and are looking for more collaborators to help expand OpenAV. For a quick test instance that you can run on your laptop, check out our quickstart.sh file in our front page README.