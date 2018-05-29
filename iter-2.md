## Content
🔹 [Iteration Goals](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-2#iteration-goal)

🔹 [Team Roles](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-2#team-roles)

🔹 [Task Management](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-2#task-management)

🔹 [Documentation](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-2#documentation)

🔹 [Product review summary](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-2#product-review-summary)

🔹 [Testing](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-2/#testing)



## Iteration Goal:
  In the previous round, among the things we did, we built a form that will be used to enter information into the database.<br/>
  In this round - we would like to present the information from the database to the client and to the admin.

### Task for this round:
* Learning Ionic due to change of the framework of the user application.
* [move by button](https://github.com/Eliyayalon/Celiac-Israel/projects/2#card-9531527)
* [move by button 2](https://github.com/Eliyayalon/Celiac-Israel/projects/2#card-9531497)
* [Extracting information to admin](https://github.com/Eliyayalon/Celiac-Israel/projects/2#card-9531505)
* [Extracting information to user](https://github.com/Eliyayalon/Celiac-Israel/projects/2#card-9531481)
* [filter resturant by location](https://github.com/Eliyayalon/Celiac-Israel/issues/17)

## Team Roles:
Our team is dynamic and issues are assigned on "as needed"-basis in each iteration.<br/>
The representative regrading professional inquires in front of our organization is Hallel Davdian.

**Libi kroizer & Eliya Ayalon** - Learning how to get data from database by using angular.<br/>
**Adiel Reuven & Hallel Davidian & Yehudit Perel** - Learning how to get data from database by using ionic, and present in user app.<br/>

## Task Management 
### Issues and boards
  * links to [issues](https://github.com/Eliyayalon/Celiac-Israel/issues). <br/>
  * links to [kanban board](https://github.com/Eliyayalon/Celiac-Israel/projects/2).

### Total Estimation
two weeks 
estimation for each iteration by milestones [ click here](https://github.com/Eliyayalon/Celiac-Israel/milestones)

### screen shots - End of round image:![task board](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/task%20board-%20iter%202.PNG)

## Documentation 
### Relevant links 
* [SRS](https://github.com/Eliyayalon/Celiac-Israel/wiki/SRS).<br/>
* [SDS](https://github.com/Eliyayalon/Celiac-Israel/wiki/SDS).<br/>
* [User Manual](https://github.com/Eliyayalon/Celiac-Israel/wiki/User-Manual).
* [Developers Manual](https://github.com/Eliyayalon/Celiac-Israel/wiki/Developers-Manual). 
* [iter0-ZFR](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-0-ZFR).
* [iter1-MVP](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP).

## Product review summary

**Admin app -**
*  Entering data 

**User app-**
* Entering data to database
* Pulling data from the database, and present in user app.


In generally, our purpose was learning how to enter and pull data from the database,
in emphasis on pulling information and learning how it is presented in the application.

## Testing
We'll check the round 1 code A. with inputs that supposed to work:

On the Add Restaurant button in the admin We will enter data into each field of data and check whether by clicking the save button the data entered in to FireBase (works)
On the Login button in the admin - we will check whether inserting an email and password and clicking on the login button will insert the email and password into the database (works)
We will check on the user app whether the buttons that supposed to switch between windows are moving to the windows we expected to move to (works) B. We will check the following "unlikely to happen" cases as well:
Incorrect password and email and click on Login - should not enter (Does not work - gets in spite of the incorrect password)
In the Phone Insert field, the number 0 is working In the beginning of the number? (Does not work)