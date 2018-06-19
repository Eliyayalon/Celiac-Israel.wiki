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


## Data Security

* Admin system pages are secure, that is, If someone try to enter the admin's pages by the URL and his is not logged in then the pages will be blocked and he'll get to the login screen

* in the user app can only enter letters in Hebrew - This will block the user from inserting code instead of input thereby breaking through the system

# Project summary
## Delivery
The product will be delivered in three ways:
             * Web site for the admin management that can be found at this Address: 
   * user application -app application for general public  that can be found at this Address:   
   * The code and comprehensive documentation will be delivered through our GitHub repository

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


