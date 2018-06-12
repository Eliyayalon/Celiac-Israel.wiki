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

### screen shots - End of round image:![task board](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/taskbord-end-iter3.png)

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
* delete data from the database(still in  process). 
* Secure the pages (done)
* Allow a user to be added to the system only after logging in (done)
* Allow the user to enter only some of the fields (done)
* Require user to enter specific fields (done)



## Retrospective
### Process 
fortunately the project progress for this iteration goes as we planned, most of task was Successfully completed but the task of delete information from the firebase in the admin interface was not finished in this iteration.

### Methods & Tools
 we are working in angular platform  using Visual Studio Code and save our code documentation using git-hub.  
each of us written his code on his own local computer' while we performed the actual merging by using github code  versioning system.

### Code review
we faced with each problem that come up by communication with each other, using helping forms.
 

## Testing
We'll check the round 3 code. 
### A. with inputs that supposed to work:

**Task Check: Only some of the fields are inserted**
We will enter only some of the fields and check whether the restaurant has been added to the database and whether it is displayed on the admin's home screen (work)

**Task Check: Page security**
* we enter url to pages inside the admin without logging in and expect that the browser will leave us on the login screen (work)
* we entered the system with an email and password and we expect the browser to enter us (work)

**Switch between pages**
The transition between pages works as expected

### B. Extreme case
*We will add a restaurant without entering one of the required fields - We expect that the system will not place the restaurant in the database 
after check: The system does not enter the restaurant - but there is an error message in the console (f12)
We'll take care of it

## Next Iteration Planning
[iteration 4](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4)
