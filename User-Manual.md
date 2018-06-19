## Overview

The app will provide information about gluten-free food according to the location chosen by the user<br/>
and additional site for  management of the user application by the celiac association admin 
The following steps will show you how to setup the app and enjoy it.


## Installation instructions
for admin use -  go to the site ( only Registered managers can connect and add anther admins).  
The user app will be uploaded to Google Play and Apple Store when it is ready for use. 
for now the application was given to the client and waiting for legal approval- Product release date depends on the decisions of the Association
 

## How to use our app

When a celiac patient searches for a restaurant / grocery store / hotel that sells gluten-free food, all he has to do is type in the search line the geographic location he is looking for. The application will provide him with the information on a list. He can choose to see the information he requested Also on a map

## Technical Support and Bugs
For any problem and technical support you can contact  by living  massage  to the association via the connected page of the user application or via the  celiac association site

# Software explanation
our project was dived to 2 part:
admin application: for management of the association
user application: for the good use  of you,general public. 
## Admin app-
To use the system - must first connect with an existing user, from this screen can not create an account - So that a user outside the organization can not sign in
![login](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/loginAdmin.png)<br/>
If the user name or password is incorrect, a notification alert pops up.<br/>
<br/>
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/%E2%80%8F%E2%80%8Falert1.JPG?raw=true)<br/>
The home screen displays all the places listed in the database, Click on the name of the place - will display the details of the place, Click Delete - will display a message "Are you sure?" If so, the place will be deleted from the database
Click Edit - you can edit the place<br/>
Clicking Add Restaurant will come to the page where you enter the restaurant details
Clicking Add User will come to the page where you add a user
A user added to the system can also add / delete and edit places.<br/>
![list places](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/%E2%80%8F%E2%80%8Fmainscreen1.JPG?raw=true)<br/>
You can filter the restaurants shown by location and type of business<br/>
![filter](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/filter.PNG)<br/>
You can edit the details of the restaurant.<br/>
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/%E2%80%8F%E2%80%8Fedit1.JPG?raw=true)
You can delete the restaurant,and the app making sure the editor really wants to delete the restaurant and he did not press the delete button accidentally.<br/>
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/delete1.JPG?raw=true)<br/>
Add restaurant screen<br/>
![add-place1](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/%E2%80%8F%E2%80%8Faddeditscreen1.JPG?raw=true)

Add user screen<br/>
![add-admin](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/adduser1.JPG?raw=true)<br/><br/>
If the email does not exist or the email is already in use or the password is too short, an alert alerts you.<br/>
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/%E2%80%8F%E2%80%8Falert2.JPG?raw=true)
## User app
home screen:<br/>
![home](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/home-page-updated.PNG)<br/>
in the home screen - need to Insert a name of place (in hebrew only)<br/>
![hebrew](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/letter-hebre-only.PNG)<br/>
Entering a location name that exists in the database will take the user to a screen that shows the existing places in the selected location<br/>
![list](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/list-resturants-updated.PNG)<br/>
Clicking on the place image will take the user to the details of the place<br/>
![details](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/place-details-updated.PNG)<br/>
Clicking the button will take the user to an explanation screen about the association and the application<br/>
![about](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/about%20user.PNG)<br/>
**Switch between pages**
The transition between pages works as expected

### B. Extreme case
*We will add a restaurant without entering one of the required fields - We expect that the system will not place the restaurant in the database 
after check: The system does not enter the restaurant - but there is an error message in the console (f12)
We'll take care of it

**Types of errors**
1. Click "Search" without writing anything
2. Search for a place that is not in the database<br/>
![needPlace](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/needPlace.PNG)
![notEexist](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/Screenshots/notEexist.PNG)


