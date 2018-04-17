# SRS - Software Requirements Specification
### Project Information
🔹 Name: Celiac-Israel
<br></br>
🔹 Team:
*  Hallel Davdian
*  Libi Kroizer
*  Adiel Reuven
*  Eliya Ayalon
*  Yehudit Perel
### Prototype & Risk Status
[SRS Review Summary](https://github.com/Eliyayalon/Celiac-Israel/wiki/SRS-Review-Summary)

### Introduction

Celiac disease is a serious autoimmune disorder that can occur in genetically predisposed people where the ingestion of gluten leads to damage in the small intestine. It is estimated to affect 1 in 100 people worldwide. Two and one-half million Americans are undiagnosed and are at risk for long-term health complications.

Currently, the only treatment for celiac disease is lifelong adherence to a strict gluten-free diet. People living gluten-free must avoid foods with wheat, rye and barley, such as bread and beer. Ingesting small amounts of gluten, like crumbs from a cutting board or toaster, can trigger small intestine damage.

Over the years, the Celiac Association in Israel has created many tools to provide services for celiac patients, in order to ensure that celiac patients in Israel will be diagnosed, treated and will anjoy a safe gluten-free diet at every stop of their lives.


### Goal
We're currently focusing on creating an app to map restaurants with a gluten-free menu based on location.
our goal is to help celiac patients or anyone who wants to avoid gluten to find restaurants more easily and enjoy a more pleasant search for a place to eat. The application will support all cell phones.the app will connect to the database to which the association's website is connected


### Scope
Our system designed to help celiac patients find restaurants that serve gluten-free food.<br></br>
The system will be a web application that is based on a client-server model.<br></br>

the client side divied to two part:<br></br>
1.Admin web application - which is the admins can edit and track the applications data: add, remove and update restaurants information on the database. The system will require admin's login. <br></br> 
2.User application - smartphone app that will be used by customers suffering from allergies to gluten. <br></br>

the server side managing the database in the firebase.<br></br>


The system will be able to display the address of the restauran that has been manually entered in Google Maps and link the user to the restaurant's website.<br></br>
The app will allow filtering by the categories that provided ([see categories](https://github.com/Eliyayalon/Celiac-Israel/wiki/SDS#persistence)).<br></br>
In the future, we may search for a restaurant based on the device's current location (GPS).


Hardware: Computer / Smart Phone / Database.<br></br>
Software: Workspace-angular.



### Glossary
|  |Term                 | Description                                                                                   |                                                      
|--|-------------------- |-----------------------------------------------------------------------------------------------|
|1 | user                | The audience for which the application meant to- people with celiac,People with gluten sensitivity and people who avoid gluten for diet reasons |  
|2 |admin                |  Directors of the celiac association, have access to managers to edit and track the app.      |                                                                    
|3 | mediator            | Software that is responsible for communication between the user ,administrator and the databasefor preventing user access to a database| 
|4|category|the general class that from it extend the following class: restaurant, hotel and shop. **for now** we are focuses in restaurant only|
                                                                                   


### Overview

The following document will display:
* Use-Case diagrams
* User Stories
* risks
* Other / Non-functioanl Requirements
* User Interface Prototype

# Use cases

### Actor & Stakeholer Table
| Actor              | goals                                                                |                                                      
|--------------------|----------------------------------------------------------------------|
| Data Base          | A DB of gluten free restaurants.                                     |                               
| Admin              | Direct access to managers to edit and track the app.                 |                                   
| user               | User usage, celiac patients to the application.                      |  

|Stakeholer          | goals                                                                |
|--------------------|----------------------------------------------------------------------|
|Investors           | App support and funding                                              |
|The owners of the restaurant | Promoting and marketing their restaurant as an accessible place for celiac patients |                                                                                                                   


### application Use-case Diagram
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Use%20Case.jpg)
### site Use-case Diagram
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Admin%20Use%20Case.jpg?raw=true)

### UC1
| Name of the scenario | Search for a restaurant by location                                                           |                                 
|----------------------|-----------------------------------------------------------------------------------------------|
| main actor           | Customer-A man looking for a restaurant                                                       |                               
| goals                | A Customer wants to find a restaurant that has gluten-free food nearby.                       |                                                                      
| Design scopes        | The association's database, user                                                              |                       
|Stakeholders and interests| Customer - look for a restaurant <br></br> The owner of the restaurant - marketing his restaurant |
| Description          | Entering the application enter a region, a locality, and a category שnd press the search button.|                                                                                                                                 
| Trigger              | The customer enters the application                                                           |      
| pre conditions       | Enters its location - to find restaurants in the area.                                        |                                                       
| Successful termination conditions | The customer comes to the restaurant and indeed the restaurant serves gluten-free food |                                                                                  
| Termination failure conditions |The customer arrives to the restaurant thst offered to him by the app and it turns out that the restaurant is not ajustment. |
| A major success scenario | 1. The system displays a main screen with catalog and search option. <br></br> 2. The customer enters the desired position. <br></br> 3. The system shows adjustments with locations. <br></br> 4. The customer chooses a match. <br></br> 5. The system allows access: to the site, receipt of a telephone number and address.|                                                                                           
|Extensions|The system does not display correct locations, does not display restaurants at all, or in the database there are restaurants that are not accessible with gluten-free food.|
|Alternative scenarios| Go into the app and search by mobile location (GPS) |                                                   
                                                   
                                     


### UC2
| Name of the scenario | Add a restaurant                                                                              |                 
|----------------------|-----------------------------------------------------------------------------------------------|
| main actor           | Admin                                                                                         |
| goals                | The manager wants to add a new restaurant that serving gluten-free food.                      |                                                                                               
| Design scopes        | Admin, The association's database.                                                            |                                
|Stakeholders and interests| Managers of the association - ongoing management of the application, Possibility of adding restaurants when needed.|
| Description          |  User or admin who uses the application, wants to add a restaurant that does not exist in the database, user can offer a new resturant and wait for the manager's approval.                                                                                |
| Trigger              | There is no requested restaurant in the existing database.                                                                                            |
| pre conditions       | Admin login, entry to app database and verification that this is indeed a restaurant offering food for celiac patients.                                                                                        |
| Successful termination conditions | The new restaurant was successfully added.                                                                                 |
| Termination failure conditions | The restaurant was not added to the database or the data entered was incorrect.                                                                                    |
| A major success scenario | 1. The system displays a main screen with a login option.<br></br>2. An app administrator logs in.<br></br>3. Entering the database.<br></br>4. Adding a restaurant and entering data.<br></br>5. Get approval that the restaurant has been successfully added. |                                                                                      
| Extensions            | The restaurant was not added to a database or added with incorrect information. |                                                                                           
| Alternative scenarios | The admin wants to update or delete a particular restaurant from the database.  |                                                                                         
          

# User Stories
|     | Story           | short description                                                           |                                                      
|-----|-----------------|-----------------------------------------------------------------------------|
| US1 | insert data     | Customer will enter region, city, and category.                             |                                                                               
| US2 | search by data  | The app will show places that are matched to the search you're looking for. |                                                                                                        
| US3 | select place    | The customer selects the place where he wants to eat and presented to him:Phone, restaurant site, location.| 
| US4 | Add a restaurant| Add a restaurant to Database by recommendations.                            |
| US5 | Remove restaurant| Remove a restaurant if it no longer meets the requirements.                |                                                                        

# Other / Non-functioanl Requirements

### Hardware Requirements
For the Site: Laptop or desktop computer.<br></br>
For the Application: SmartPhone.

### Software Requirements
firebase .<br></br> database.<br></br> google addres.

### Additional Requirements
1.The application should be user friendly.<br></br>
2.The management interface rests-An edit option (add / remove restaurant) will be convenient for the manager.

# User Interface Prototype
### Application interface
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/prototype.jpg?raw=true)
### Admin interface
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/prototypeAdmin.jpg?raw=true)

# Requirements Table (optional)