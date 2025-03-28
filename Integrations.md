OpenAV’s open design makes it easy to retrieve room data and integrate it with custom solutions for various purposes. At Dartmouth, we’ve implemented several integrations to streamline our operations.

### Dashboard

A custom React webpage acts as a place to quickly see information about all of our rooms and take actions like powercycle a device, powercycle an orchestrator, or edit the list of hardware for a room. It queries our GitHub repo with room configuration files to display information about all of our rooms. It also checks with each orchestrator to get their latest status and display any errors that they may have. This is all behind access control as well so that only AV technicians and engineers are able to access the dashboard.

### Lecture Capture

We combine data from EMS (our room reservation system), Canvas (our learning management system), and custom Dartmouth APIs to track which lectures are scheduled in which rooms. This enables us to automatically start recordings based on the schedule and upload them to the appropriate course folder. At Thayer, all classes are recorded and uploaded to a course’s Panopto folder, where faculty can choose whether or not to publish the recordings. In Arts & Sciences, course recordings are scheduled per request each term. A course notifies us that they would like to have their classes recorded, we check a box, and all of their class recordings for the term are scheduled automatically.

The schedule is updated every morning in order to capture last minute changes. If a class moves from one OpenAV room to another, it will still be recorded and uploaded to their folder without the faculty needing to do anything.

We use Airtable to manage lists of devices, rooms, courses, and the recording schedule. A server running in a virtual machine pulls this data from Airtable and uses FFMPEG to record RTSP streams from the room’s cameras and a Magewell streaming encoder. The cameras capture both video and audio from the room, while the Magewell streams content displayed on a room’s screen.

### Room Scheduling

We display room schedules on tablets placed outside each room, pulling data from our room reservation systems. Currently, we support integration with both EMS and Outlook calendars. We can also use data from the room's orchestrator to know whether the room is being recorded or in a Zoom meeting and display that on the tablet to inform anyone entering the room.

![Room Schedule Display Example](https://github.com/user-attachments/assets/d5de0387-f029-4a90-93db-b0663f51c3dc)