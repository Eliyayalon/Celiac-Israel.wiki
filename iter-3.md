## Content
🔹 [Iteration Goals](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-3/#iteration-goal)

🔹 [Task Management](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-3/#task-for-this-round)

🔹 [Team Roles](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-3/#team-roles)

🔹 [Meeting Summary](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-3/#meeting-summary)



## Iteration Goal:
  In this round - we would like to do:
* Secure the pages
* Allow a user to be added to the system only after logging in
* Allow the user to enter only some of the fields
* Require user to enter specific fields
* Allow delete restaurant


### Task for this round:
* [Page security](https://github.com/Eliyayalon/Celiac-Israel/issues/21)
* [Delete from DB](https://github.com/Eliyayalon/Celiac-Israel/issues/41)
* [Registration will be within the system](https://github.com/Eliyayalon/Celiac-Israel/issues/35)
* [Display only the fields filled to that place](https://github.com/Eliyayalon/Celiac-Israel/issues/38)

## Team Roles:
**Libi kroizer & Eliya Ayalon** - work on the **admin** app .<br/>
**Adiel Reuven & Hallel Davidian & Yehudit Perel** - work on the **user** app.<br/>

## Meeting Summary
After we met with the members of the association, And showed them the two apps we had prepared
Their additional requirements were the following:

### -----in the Admin------
* Add a field to the business type
* Change food type to restaurant type
* Display only the fields filled to that place
* Add a date added or updated - also to the user
* You can update this date (second priority)
* Filter by specific fields: Location Date and type of business - only in the admin (third priority)
* Add Field Activity Area (Ltring)
* Registration will be within the system !!
* English support

### -----in the User------
* Change the error message to a Hebrew message
* Filter by specific fields: Type of business Type of restaurant
* Insert text into nav aboat
* Have an email link in contact

### The two tasks of the Association's first priority
* Page security - first preference
* Pop-up at login with terms of use that must press OK 

## ------------------------- 

### Total Estimation
two weeks 
estimation for each iteration by milestones [ click here](https://github.com/Eliyayalon/Celiac-Israel/milestones)

### screen shots - End of round image:![task board](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/%E2%80%8F%E2%80%8Fboard.JPG?raw=true)

## Documentation 
### Relevant links 
* [SRS](https://github.com/Eliyayalon/Celiac-Israel/wiki/SRS).<br/>
* [SDS](https://github.com/Eliyayalon/Celiac-Israel/wiki/SDS).<br/>
* [User Manual](https://github.com/Eliyayalon/Celiac-Israel/wiki/User-Manual).
* [Developers Manual](https://github.com/Eliyayalon/Celiac-Israel/wiki/Developers-Manual). 
* [iter0-ZFR](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-0-ZFR).
* [iter1-MVP](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP).

## Product review summary

**Admin app - **
* delete data from the database(still in  process). 
* Secure the pages (done)
* Allow a user to be added to the system only after logging in (done)
* Allow the user to enter only some of the fields (done)
* Require user to enter specific fields (done)


In generally, our purpose was learning how to enter and pull data from the database,
in emphasis on pulling information and learning how it is presented in the application.

## Retrospective
### Process 
fortunately the project progress for this iteration goes as we planned, most of task was Successfully completed but the task of extracting information from the firebase in the admin interface was not finished in this iteration.

### Methods & Tools
 we are working in angular platform  using Visual Studio Code and save our code documentation using git-hub.  
each of us written his code on his own local computer' while we performed the actual merging by using github code  versioning system.

### Code review
During  this iteration  we encountered in many code  problems Such as: technical problems in the github system-on some computers, the applications could not run(githab 's synchronization problem). 
 
we faced with each problem that come up by communication with each other, using helping forms.
 

## Testing
We'll check the round 2 code. 
### A. with inputs that supposed to work:
* We will enter data to the database through the administrator's website and check whether they are displayed in the 
  user's app and on the admin site. (Currently it works in the user but not in the admin)

* In this round, we also made bindings between pages. To test this, we checked that every button clicked went to the required page.
* enter a location that does not exist in the database, expect to receive an error message(work).
.

### B. Extreme case
* Insert empty input into user's location field, expect to receive an error message(work). 

## Next Iteration Planning
[iteration 3](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-3)
