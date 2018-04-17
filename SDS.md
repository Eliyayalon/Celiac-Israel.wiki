# SDS - Software Design Specification
## Introduction Document Goals
This document will describe the system architecture and design of our project This document will provide several views of the system's design in order to
* Preparation for the realization of our software.
* Checking correctness of software design.
* Handling non-functional requirements (constraints)
* Responding to risks
* split the tasks of the implementation between team members.
* Save coding cumbersome.
* Realizing preparation clearly code.
* helps us Management - understand the amount of work and track the progress.

In this document you will find several diagrams:  Class diagram and state chart.

## Main Product Features & Capabilities
### Admin application
| | Capability |Description | Risk level |
|-|-----------|------------|------------|
| 1 |login| the admin needs to be able to connect to the system with their permissions for getting fully track and management of the app data| low |
| 2 |  data management |the system allows to add, remove or edit data of wanted restaurant | low |
| 3 | Statistics | Distribution of data, halves, follow-ups after visitors| high |
### user application
| | Capability |Description | Risk level |
|-|-----------|------------|------------|
| 1 |finding restaurant |the system Supports finding restaurant by entering wanted place or location| low |
| 2 |  filtering options |the system will support filtering places by options that the user can check | high |
| 3 | Shows the coordinates of restaurants on a map |the system will work with Google Address and can open Google Maps on customer device by choice | low |
| 4 | device location | Shows the location of the restaurant by device location | high |
| 5 | google address  | Will see the location of the restaurant on the maps | low |
| 6 | Comments and Ratings | Customers can rate and comment on the restaurant experience | high |



### Related Documentation
* [Risk Management](https://github.com/Eliyayalon/Celiac-Israel/wiki/Inception#risk-management)
* [user manual](https://github.com/Eliyayalon/Celiac-Israel/wiki/User-Manual)
## UML Modeling
### Class Diagram
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/classDiagram.jpg?raw=true)
### CRC Cards
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/CRC.PNG?raw=true)
### Sequence Diagram: User
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/UserSequenceDiagrame.jpg?raw=true)
### Sequence Diagram: Admin
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/AdminSequenceDiagram.jpg?raw=true)
### Statechart Digram: User
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/User%20stateChart.jpg?raw=true)
### Statechart Digram: Admin
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Admin%20StateChart.jpg?raw=true)

## Persistence:
The application's data will be stored in the DataBase that we will create on the firebase server.
We'll create the database using a mongo.
The admin interface (web site)  and user interface (app) will extract data from the DataBase.
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/dataBaseDiagram.jpg?raw=true)
**NOTE:** The class diagram describes the list of all wanted feature by the customer , in the system. 
We are now focusing only on restaurants requirements.

## Non-functional Requirements:
1.**security** - The information stored in the database will be secure through services provided by firebase.  

2.**speed** - 
* The speed between page transition will be a quarter of a second.
* The system will disconnect after 10 minutes without using the administrator interface. 

3.**availability** - The user application will be available permanently without the need to register in advance.

4.**Mobility** - The system is a web interface that will be compatible with all platforms (such as Android and iPhone).

5.**Usefulness** - The system will support the Hebrew language and will be suitable for people with a basic computer background.


