## Overview

The app will provide information about gluten-free food according to the location chosen by the user<br/>
The following steps will show you how to setup the app and enjoy it.

## Installation instructions

The app will be uploaded to Google Play and Apple Store when it is ready for use.
Search  **celiac - Isreal** and press the Install button

## How to use our app

When a celiac patient searches for a restaurant / grocery store / hotel that sells gluten-free food, all he has to do is type in the search line the geographic location he is looking for. The application will provide him with the information on a list. He can choose to see the information he requested Also on a map

## Technical Support and Bugs
For any problem and technical support you can contact via github  by living  massage in the github-account of one of our member of this projects.

# Software explanation
## Admin app
To use the system - must first connect with an existing user, from this screen can not create an account - So that a user outside the organization can not sign in
![login](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/loginAdmin.png)
The home screen displays all the places listed in the database, Click on the name of the place - will display the details of the place, Click Delete - will display a message "Are you sure?" If so, the place will be deleted from the database
Click Edit - you can edit the place<br/>
Clicking Add Restaurant will come to the page where you enter the restaurant details
Clicking Add User will come to the page where you add a user
A user added to the system can also add / delete and edit places.<br/>
![list places](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/list%20places%20admin.png)<br/>
You can filter the restaurants shown by location and type of business<br/>
![filter](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/filter.PNG)<br/>
Add restaurant screen<br/>
![add-place1](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/addPlace1.PNG)
![add-place2](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/addPlace2.PNG)
Add user screen<br/>
![add-admin](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/add-admin.png)<br/><br/>
## User app
home screen:<br/>
![home](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/homeUser.PNG)<br/>
in the home screen - need to Insert a name of place (in hebrew only)<br/>
![hebrew](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/hebrewOnly%20user.PNG)<br/>
Entering a place name that exists in the database will take the user to a screen that shows the existing places in the selected location<br/>
![list](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/list%20of%20places%20user.PNG)<br/>
Clicking on the place image will take the user to the details of the place<br/>
![details](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/Details%20user.PNG)<br/>
Clicking the button will take the user to an explanation screen about the association and the application<br/>
![about](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/about%20user.PNG)<br/>

**Types of errors**
1. Click "Search" without writing anything
2. Search for a place that is not in the database<br/>
![needPlace](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/needPlace.PNG)
![notEexist](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/notEexist.PNG)


## Data Security

* Admin system pages are secure, that is, If someone try to enter the admin's pages by the URL and his is not logged in then the pages will be blocked and he'll get to the login screen

* in the user app can only enter letters in Hebrew - This will block the user from inserting code instead of input thereby breaking through the system

## Development process
The development process was divided into 4 iterations in the Agile style. 
The duration of each round was two weeks.<br> 
The first round - the purpose of this iteration was to start writing code, opening projects in Angular of admin and user systems(MVP - minimal viable product), and starting of the review working with a database.<br>
Round 2 - The purpose of the this round was to extract data from the database and to present it in an admin and user apps.<br>
Round 3 - Data Security – implementation security requirements such as securing pages and inserting permitted information.<br>
Round 4 - Last round, the end of the two apps, some corrections and improved visibility of the applications.<br>

* The two-week range for each round was an appropriate duration because each round had quite a few tasks to do and finish.
At the end of each round we received a grade on the work, and it helped us in understanding how to perform security testing software improvements that we did not pay attention it.In addition, providing a grade on each round gives a good incentive to edit the documents effectively.

## Working with Git and Github:
One of the amazing tools we've acquired thanks to our course in software engineering, it's working with git and github.
In the past, when we worked in previous courses in pairs on projects where we were writing code, we always found it hard to combine the codes.
When we started the project we had a great fear of this issue because we were working with a team of five people.
the moment the lecturer introduced us to git, the work became more fluid and easier to perform

## Lessons from the project:

After we experienced the different systems, and encountered difficulties we realized that there are things that should be done next time to improve and streamline the work:
1. Understand in depth the systems used before starting to work with them (In our case: Github, Desktop , Visual Basic and Firebase) In order not to get stuck in the middle of the project.
2. Should more clearly divide the tasks among the team members and determine more specific schedule for each task.
3. Tests !!! - One of our most important lessons is to test the project all the time over and over, every time when edit the code  should check that it did not hit the previous functionality
Which leads to another lesson - it is useful to work with automated testing software,
This means that tests will run on the project and will check all the functionality frequently.

* Working with the customer was significant and contributing. This was the first time we developed a real product, so the motivation to do the project was really high.

