# Last iteration
## Content
🔹 [Iteration Goals](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4/#iteration-goal)<br/>
🔹 [Team Roles](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4/#team-roles)<br/>
🔹 [Task for this round](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#task-for-this-round)<br/>
🔹 [Documentation](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#documentation)<br/>
🔹 [Product review summary](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#product-review-summary)<br/>
🔹 [Retrospective](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#retrospective)<br/>
🔹 [Testing](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#testing)<br/>
### Project summary
🔹[Development process](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#development-process)<br/>
🔹[Delivery](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4t#delivery)<br/>
🔹 [Lessons and conclusions](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4t#development-process)<br/>
🔹[Data Security](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#data-security-1)<br/>
🔹[Our Team Values](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#our-team-values)<br/>
🔹 [Our future plans with the Celiac Association App](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-4#our-future-plans-with-the-celiac-association-app)<br/>

## Iteration Goal:
  In this round - we would like to finish both apps :
* Continue editing and deleting from the database
* Filter restaurants in the admin by date
*  fix Filter restaurants in the user
* fix login
* final design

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
* [iter2](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-2).
* [iter3](https://github.com/Eliyayalon/Celiac-Israel/wiki/iter-3)

## Product review summary
**Admin app -** 
* We've improved the sign-in system to the app
  This means, before that, each user-name and password could be entered to the system,
  And now only registered people in the database can log-in.
* We added a circle that shows a loading while the page loads
  So that the user does not think the software is stuck
  And understand that he must wait
* We finished the possibility of editing a restaurant and delete restaurant.

**User app -** 
* We designed the app

In general, we dealt in this iteration  on the last Feature , with emphasis on the design of the applications, and met all the requirements we agreed on

## Retrospective
### Process 
We have completed all the requirements of the customer, both applications are ready!
### Methods & Tools
 we are working in angular platform  using Visual Studio Code and save our code documentation using git-hub.  
each of us written his code on his own local computer' while we performed the actual merging by using github code  versioning system.

### Code review
we faced with each problem that come up by communication with each other , using helping forms and by And consulting with our Course guides.
 

## Testing
We'll check the round 4 code. 
### A. with inputs that supposed to work:

**Login check:**
* Enter a user name and password that exists in the DB, And we expect to enter the pages of the admin (work).
* Enter a user name and password that does not exist in the DB, And we expect to message 'user-name or password incorrect' (work).

**Delete button**
* we push on delete button - and expecting that the resturnt that we try to delete - delete from the DB (work).

**Edit button**
* we push on delete button, and made some changes - expecting that the details have changed in the database, in the user, in the admin (in the adin work, in the DB there are some problems).


## Data Security

* Admin system pages are secure, that is, If someone try to enter the admin's pages by the URL and his is not logged in then the pages will be blocked and he'll get to the login screen

* in the user app can only enter letters in Hebrew - This will block the user from inserting code instead of input thereby breaking through the system

# Project summary
## Development process
The development process was divided into 4 iterations in the Agile style. 
The duration of each round was two weeks.<br> 
The first round - the purpose of this iteration was to start writing code, opening projects in Angular of admin and user systems(MVP - minimal viable product), and starting of the review working with a database.<br>
Round 2 - The purpose of the this round was to extract data from the database and to present it in an admin and user apps.<br>
Round 3 - Data Security – implementation security requirements such as securing pages and inserting permitted information.<br>
Round 4 - Last round, the end of the two apps, some corrections and improved visibility of the applications.<br>

## Delivery
The product will be delivered in three ways:
   *  Web site for the admin management that can be found at this Address:
   * user application -app application for general public  that can be found at this Address:  
   * The code and comprehensive documentation will be delivered through our GitHub repository

# Lessons and conclusions
## Project-wide retrospective
### agile method
The two-week range for each round was an appropriate duration because each round had quite a few tasks to do and finish.
At the end of each round we received a grade on the work, and it helped us in understanding how to perform security testing software improvements that we did not pay attention it.In addition, providing a grade on each round gives a good incentive to edit the documents effectively.

### Working with Git and Github -  main topic discussion 
One of the amazing tools we've acquired thanks to our course in software engineering, it's working with git and github.
In the past, when we worked in previous courses in pairs on projects where we were writing code, we always found it hard to combine the codes.
When we started the project we had a great fear of this issue because we were working with a team of five people.
the moment the lecturer introduced us to git, the work became much easier to perform

### working with the client
Working with the customer was significant and contributing. This was the first time we developed a real product, so the motivation to do the project was really high.</br>
and the were very understanding and pleasant clients to work with.



After we experienced the different systems, and encountered difficulties we realized that there are things that should be done next time to improve and streamline the work:
*  Understand in depth the systems used before starting to work with them (In our case: Github, Desktop , Visual Basic and 
   Firebase) In order not to get stuck in the middle of the project.
*  Should more clearly divide the tasks among the team members and determine more specific schedule for each task.
* Tests !!! - One of our most important lessons is to test the project all the time over and over, every time when edit 
  the code should check that it did not hit the previous functionality
  This means that tests will run on the project and will check all the functionality frequently.
* Do not take on tasks that we can not stand by them , as a result of luck of experience and time
  for example, we did not manage to reach a part of a map connection and reached an agreement with the client that we 
  would not do this


## Data Security
We took care of securing the information in both admin and user app by doing the following: 
* prevent unregistered users from logging in
* Make sure that only an existing user can add a new user
* Make sure that when we pull or delete information from Firebase, the system works seamlessly without bugs and loopholes

* in the user app the user can only enter letters in Hebrew - This will block the user from inserting code instead of input thereby breaking through the system

## Our Team Values
As a group of five people, it was very important for us to maintain a pleasant atmosphere during the project -  we always raised our problems with the group and solved them together.
It was also important to us that the work should be divided equally in the team, therefore we always divided the work into small parts so that we would all contribute equally.
Throughout the project we helped one another when an unresolved problem arose.
We think that we have met the goals of the teamwork that we set for ourselves.

## Our future plans with the Celiac Association App
At the moment, we have no plans to continue working on the application. 
In the future we may want to continue with them as a final project in the fourth year of our studies, or perhaps with a symbolic fee, but we can't make any commitments.
The entire code is in github, if our clients want to continue with the project we will be happy to answer questions about the written code.
