Here we will document the choices made for the project structure.

# Architecture design
The architecural design of this application consists of a combination of mutliple design patterns, namely:
* Micro-service architecture
* Event Driven Architecture
* API gateway/ backend for frontend pattern

The current architectural design is as follows:
![Architecural design image](https://github.com/Baby-Monitor-Simulator/.github/blob/main/attachments/Baby%20Monitor%20C2%20System%20Architecture.png)

# Message bus conventions
All events published on the messagebus should follow a convention adhering to best practices. Here is an example of the convention used to this point:
![Mbus conventions](https://github.com/Baby-Monitor-Simulator/.github/blob/main/attachments/mbus_convention.png)

# Roles in the application
There are three roles in the application, all users have participant permissions and the Admin also has instructo permissions.
* Participant: Participate in lobbies, scenarios
* Instuctor: Create scenario, Create lobby, remove lobby
* Admin: Assign roles

