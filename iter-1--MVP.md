
# Iteration 1 - Minimal viable product
## Content
  🔹 [Iteration Goals](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP#iteration-goal)

  🔹 [Team Roles](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP#team-roles)

  🔹 [Task Management](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP#task-management-%D7%94%D7%9C%D7%9C-%D7%AA%D7%A2%D7%93%D7%9B%D7%A0%D7%99-%D7%90%D7%AA-%D7%94%D7%A7%D7%A0%D7%91%D7%9F-%D7%95%D7%94%D7%9E%D7%99%D7%99%D7%9C%D7%A1%D7%98%D7%95%D7%9F-%D7%9B%D7%93%D7%99-%D7%A9%D7%A0%D7%95%D7%9B%D7%9C-%D7%9C%D7%A2%D7%A9%D7%95%D7%AA-%D7%9C%D7%94%D7%9D-%D7%A6%D7%99%D7%9C%D7%95%D7%9E%D7%99-%D7%9E%D7%A1%D7%9A)

  🔹 [Documentation](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP#documentation)

  🔹[Product review summary](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP#product-review-summary)

  🔹 [Meeting Summaries](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP#meeting-summary)

  🔹 [Retrospective](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP#retrospective)

  🔹[Testing](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP#testing)

  🔹 [Next Iteration Planning](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP#next-iteration-planning)

## Iteration Goal
1. Firebase authentication for the admin wab app - understand how we create a new user and password and add it to the DB or alternatively, generate authentication with Google / Facebook / Twitter account, etc.
2. Builiding the core code for the user and admin apps(basic functionality) -We will start writing the project code in Angular. In this iteration, our focus will not be on the functionality of the code, but rather on writing a good structured skeleton.
3. Learn to work with firebase - create fictitious tables to practice working with DB
4. Basic design for both user and admin apps

## Team Roles
Our team is dynamic and issues are assigned on "as needed"-basis in each iteration.<br/>
The representative regrading professional inquires in front of our organization is Hallel Davdian.

**Hallel Davidian & Yehudit Perel** - Create a screen of adding a restaurant in the admin interface, conect the data that the admin insert on the app into the database.<br/>
**Libi kroizer & Eliya Ayalon** - Create the screen login of the admin and create authentication by connecting to firebase.<br/>
**Adiel Reuven** - Create all user interface screens and switch between screens.<br/>

## Task Management 
### Issues and boards
  * links to [issues](https://github.com/Eliyayalon/Celiac-Israel/issues). <br/>
  * links to [kanban board](https://github.com/Eliyayalon/Celiac-Israel/projects/2).

### Tasks that have been closed
[zfr](https://github.com/Eliyayalon/Celiac-Israel/issues/4)
[make screen for add or edit restaurant](https://github.com/Eliyayalon/Celiac-Israel/issues/9)
[Admin authentication ](https://github.com/Eliyayalon/Celiac-Israel/issues/7)

### Total Estimation
two weeks 
estimation for each iteration by milestones [ click here](https://github.com/Eliyayalon/Celiac-Israel/milestones)

### screen shots - End of round image:
![](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/tasksBoard.png)

## Documentation 
### Relevant links 
* [SRS](https://github.com/Eliyayalon/Celiac-Israel/wiki/SRS).<br/>
* [SDS](https://github.com/Eliyayalon/Celiac-Israel/wiki/SDS).<br/>
* [User Manual](https://github.com/Eliyayalon/Celiac-Israel/wiki/User-Manual).
* [Developers Manual](https://github.com/Eliyayalon/Celiac-Israel/wiki/Developers-Manual). 
* [iter0-ZFR](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-0-ZFR)

## Product review summary

**Admin app -**
*  create the  main page  that apply the admmin to login  or sign up to the application by given is email address and password  
*  create the structure of the database according to the required criteria 
were in each page we  enabled  entered data to  be saved in the fire-base.

**User app-**
* create all  the need page for the app and and and  find how   supported the functionality of switching pages

In generally, we succeeded to do all the tasks that was  defined ,for this iteration.
 test the functionality and verify that it work as wanted.


## Meeting Summary
In this iteration we unfortunately could not meet up with the association
but we continued to manage a continuous phone contact for each question  or important update we had.

### important point that came up at the conversation  
*  agreed  to change  from working with azur serveries, as the wanted in the beginning ,  to fire-base frame work. 
* agreed to pay  for using API service if need to. 
* fully understandable of the required criteria of database
 
## Retrospective
### Process 
fortunately the project progress for this iteration goes as we planned, each task was fulfilled and for each problem, found solution

### Methods & Tools
 we are working in angular platform  using Visual Studio Code and save our code documentation using git-hub.  
each of us written his code on his own local computer' while we performed the actual merging by using github code  versioning system.

### Code review
During  this iteration  we encountered in many code  problems Such as   app design pages , switching pages, connection to the fire-base .
we faced with each problem that come up by communication with each other, using helping forms and by And consulting with our Course guides
 
## Testing

We'll check the round 1 code
### A. with inputs that supposed to work:
* On the Add Restaurant button in the admin 
We will enter data into each field of data and check whether by clicking the save button the data entered in to FireBase (works)
* On the Login button in the admin - we will check whether inserting an email and password and clicking on the login button will insert the email and password into the database (works)
* We will check on the user app whether the buttons that supposed to switch between windows are moving to the windows we expected to move to (works)
### B. We will check the following "unlikely to happen" cases as well:
* Incorrect password and email and click on Login - should not enter
(Does not work - gets in spite of the incorrect password)
* In the Phone Insert field, the number 0 is working
In the beginning of the number? (Does not work)


## Next Iteration Planning
[iteration 2](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-2)


