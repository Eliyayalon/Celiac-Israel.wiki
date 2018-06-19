# Last iteration
## Content
🔹 [Iteration Goals](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4/#iteration-goal)<br/>
🔹 [Team Roles](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4/#team-roles)<br/>
🔹 [Task for this round](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#task-for-this-round)<br/>
🔹 [Documentation](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#documentation)<br/>
🔹 [Product review summary](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#product-review-summary)<br/>
🔹 [Retrospective](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#retrospective)<br/>
🔹 [Testing](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#testing)<br/>

## Iteration Goal:
  In this round - we would like to finish both apps :
* Continue editing and deleting from the database
* Filter restaurants in the admin by date
* Filter restaurants in the user
* fix login

## Task for this round:
* [Filter Admin](https://github.com/Eliyayalon/Celiac-Israel/issues/36)
* [Delete from DB](https://github.com/Eliyayalon/Celiac-Israel/issues/41)
* [Filter User](https://github.com/Eliyayalon/Celiac-Israel/issues/30)
* [fix login](https://github.com/Eliyayalon/Celiac-Israel/issues/43)

## Team Roles:
**Libi kroizer & Eliya Ayalon** - work on the **admin** app .<br/>
**Adiel Reuven & Hallel Davidian & Yehudit Perel** - work on the **user** app.<br/>


### Total Estimation
two weeks 
estimation for each iteration by milestones [ click here](https://github.com/Eliyayalon/Celiac-Israel/milestones)

### screen shots - End of round image:

![task board](https://github.com/Eliyayalon/Celiac-Israel/blob/master/image/taskboard-iter4.PNG)

## Documentation 
### Relevant links 
* [SRS](https://github.com/Eliyayalon/Celiac-Israel/wiki/SRS).<br/>
* [SDS](https://github.com/Eliyayalon/Celiac-Israel/wiki/SDS).<br/>
* [User Manual](https://github.com/Eliyayalon/Celiac-Israel/wiki/User-Manual).
* [Developers Manual](https://github.com/Eliyayalon/Celiac-Israel/wiki/Developers-Manual). 
* [iter0-ZFR](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-0-ZFR).
* [iter1-MVP](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-1--MVP).

## Product review summary

**Admin app -** ---------------------------------------------change
* delete data from the database(still in  process). 
* Secure the pages (done)
* Allow a user to be added to the system only after logging in (done)
* Allow the user to enter only some of the fields (done)
* Require user to enter specific fields (done)



## Retrospective
### Process ---------------------------------------------change
fortunately the project progress for this iteration goes as we planned, most of task was Successfully completed but the task of delete information from the firebase in the admin interface was not finished in this iteration.

### Methods & Tools
 we are working in angular platform  using Visual Studio Code and save our code documentation using git-hub.  
each of us written his code on his own local computer' while we performed the actual merging by using github code  versioning system.

### Code review
we faced with each problem that come up by communication with each other, using helping forms.
 

## Testing ---------------------------------------------change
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
