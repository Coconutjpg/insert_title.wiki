# **Requirements Analysis, Specification, and Completion for Sprint 4** #

## Requirements Analysis and Specification ##

Requirements need to be documented; traceable; actionable and testable. In sprint 1, we focussed primarily on having the requirements be traceable and actionable. In this sprint, we went in with the knowledge to accomplish most tasks that were of the exact nature as prior tasks, thankfully, in this sprint, there were only a few topics that would need to be researched in order to provide the new functionalities that were requested by the product owner. This led to the documented; traceable; actionable, and testable requirements in this sprint. This document hereby shows the process we used to document the current sprints requirements.

The following 5 requirements were given by the customer for this sprint:
1.	Incorporating a rating system such that the users can rate products. These ratings will be what determine what rating score will be displayed on the product page.
2.	Users should be able to write optional comments when creating their ratings that will be displayed on the products page.
3.	Users should be able to view their prior orders.
4.	Users should be able to change the details related to their accounts.

As with the prior sprint, we decided to split the project into several categories, with each team member choosing which category they would like to be a part of. The list of the categories and the corresponding members is as follows:
•	Admin: Nelson Okafor (2323965); Duran Reddy (2353785)

•	Back-end: Michael Coker (2277795); Dylan Tjabring (2302997); Ama Commey (2312836); Yoshailen Michael (2338894); Hewitt Nyambalo (2362907)

•	Database: Liam Carstens (2304903); Duran Reddy (2353785)

•	Front-End: Michael Coker (2277795); Ama Commey (2312836); Hewitt Nyambalo (2362907); Nelson Okafor (2323965)

•	GitHub: Yoshailen Michael (2338894); Hewitt Nyambalo (2362907)

•	Testing: Dylan Tjabring (2302997); Liam Carstens (2304903); Yoshailen Michael (2338894) 


As with the prior sprint, the requirements were divided into user stories; tasks, and user acceptance tasks based on the individuals in the group. All these tasks were individually considered and made by each team respectively on the first day that was agreed upon to start the sprint (25/05/2022). The following represents how each team split up the requirements into their user stories; tasks and user acceptance tasks


### Admin: (Nelson, Duran) ###

• No tasks here are related to the user stories, this role is solely used to keep track of events and items as well as the creation of the necessary documentation for each sprint.



### Back-End: (Michael, Dylan, Ama, Yoshailen, Hewitt) ###

Requirement 1: Incorporating a rating system such that the users can rate products. These ratings will be what determine what rating score will be displayed on the product page.

> 1. User stories:
> > 1.1 As a user, I can rate a product that I have already purchased so that the rating displayed is more akin to the rating of past users who have purchased the product
> > 1.2 As a user, I can view the ratings of all the products which are determined based on past user experience so that I can make an informed decision before I purchase the product

> 2. Tasks:
> > 2.1 Get all the users purchased objects from their JSON file (US: 1.1)

> > 2.2 Get values that are entered from the front end (US: 1.1)

> > 2.3 Check if they purchased the product in question (US: 1.1)

> > 2.4 Display toast message saying that their rating was received (US: 1.2)

> > 2.5 Refresh the page to load their rating in (US 1.2)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user, when after I purchase a product then I can give it a rating (US: 1.1)

> > 3.2 Given that I am a user, when I rate a product, then the rating of the product should be influenced based on my rating (US 1.2)

Requirement 2: Users should be able to write optional comments when creating their ratings that will be displayed on the products page.

> 1. User Stories:
> > 1.1 As a user, I can optionally provide a short message alongside my review so that I can articulate my point better

> 2. Tasks:
> > 2.1 Call the firebase addRating (US: 1.1)

> > 2.2 Provide a toast message if the review was added (US: 1.1)

> > 2.3 Refresh the page (US: 1.1)

> > 2.4 Get rating data from the front end (US: 1.1)

> > 2.5 Language filter (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I give a rating for a product that I have already purchased, then I can add a snippet of text alongside such a review that will be displayed on the product page

Requirement 3: Users should be able to view their prior orders.

> 1. User Stories:
> > 1.1 As a user, I can view my prior orders so that I can see what I have already purchased as well as the current stage of the order

> 2. Tasks:
> > 2.1 call getOrder function for all of the users orders (US: 1.1)

> > 2.2 Pass the data to front end (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a registered user when I try to access my previous orders page, all of my prior orders will be displayed


Requirement 4: Users should be able to change the details related to their accounts.

> 1. User Stories:
> > 1.1 As a user, I can change the details of my account so that if there are any lifestyle changes, my details would be accurately displayed


> 2. Tasks:
> > 2.1 Validate user input (US: 1.1)

> > 2.2 Display toast messages for the relevant errors or successes (US: 1.1)

> > 2.3 Call the database function (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I change my account details, then this change will be seen throughout my further interactions within the app


### Database: (Liam, Duran) ###

Requirement 1: Incorporating a rating system such that the users can rate products. These ratings will be what determine what rating score will be displayed on the product page. (Non-functional requirement)

> 1. Tasks:
> > 1.1 Create a createRating method

> > 1.2 Change user profile to get a list of all products that they have purchased so that we can allow them to createRatings only if they have purchased the product

> > 1.3 Have the products in the database have a reference to the actual rating and store the rating with that reference

> > 1.4 Don't store the ratings on the product, rather calculate them each time getProduct is called based on the ratings for that product so far

> 2. User Acceptance Tasks (just for testers):
> > 2.1 When a rating is created, check the failed/success value of the method (T: all)


Requirement 3: Users should be able to view their prior orders.

> 1. User Stories:
> > 1.1 As a user, I can view my prior orders so that I can see what I have already purchased in the past

> 2. Tasks:
> > 2.1 Create a getOrders function (US: 1.1)

> > 2.2 Add a field in the user's doc to store all their prior orders (US: 1.1)

> > 2.3 Change arrival date to be TBD which will be used as a placeholder in the future (US: 1.1)


> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I try to access my prior orders page then all my prior orders will be displayed


Requirement 4: Users should be able to change the details related to their accounts.

> 1. User Stories:
> > 1.1 As a user, I can change the details of my account so that if there are any lifestyle changes, my details would be accurately displayed

> 2. Tasks:
> > 2.1 Research on how to change native firebase auth details (US: 1.1)

> > 2.2 Create a function to change fields in the user document and the auth (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I change my account details, then this change will be propagated throughout all future interactions within the app


### Front-End: (Michael, Ama, Hewitt, Nelson) ###

Requirement 1: Incorporating a rating system such that the users can rate products. These ratings will be what determine what rating score will be displayed on the product page.

> 1. User stories:
> > 1.1 As a user, I can rate a product that I have already purchased so that the rating displayed is more akin to the rating of past users who have purchased the product


> 2. Tasks:
> > 2.1 Create review component (US: 1.1)

> > 2.2 Create star rating component (US: 1.1)


> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user, when I have bought a product, then I can create a rating for said product (US: 1.1)


Requirement 3: Users should be able to view their prior orders.

> 1. User Stories:
> > 1.1 As a user, I can view my prior orders so that I can see what I have already purchased in the past

> 2. Tasks:
> > 2.1 Write code to create cards based on the prior orders (US: 1.1)

> > 2.2 Make card components to display details associated with each order (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user, when I view my prior orders page, then I can view all my prior order details individually or in bulk (US: 1.1)

Requirement 4: Users should be able to change the details related to their accounts.

> 1. User Stories:
> > 1.1 As a user, I can change the details of my account so that if there are any lifestyle changes, my details would be accurately displayed

> 2. Tasks:
> > 2.1 Create another details page where the user can edit their user details (US: 1.1)

> > 2.2 Include a button to save their changes (US: 1.1)


> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I change my account details, then this change will be propagated throughout all future interactions within the app


### GitHub: (Yoshailen, Hewitt) ###
• No tasks here are related to the user stories, this role is solely used for software configuration management, which is a requirement of each sprint.



### Testing: (Dylan, Liam, Yoshailen): ###
• No tasks here are related to the user stories, this role is solely used to test the software and ensure that it is reliable, which is a requirement of each sprint

## Completion ##

The following is the list of all the tasks that the members of each group accomplished, including the tasks that are not related to user stories:

### Admin ###
* Nelson
1. Updated UMLs

* Duran
1. Did admin notes
2. Did user story breakdowns with each team
3. Created the requirements document for this sprint
4. Created and maintained the proof of scrum meetings for this sprint
5. Updated UMLs to make them more visible


### Back-End ###
* Michael
1.Worked on cookies 
2.Worked on displaying orders 
3.Worked on logic for details page

* Ama
1. Implemented logic for show and update details page

* Yoshailen
1. Implemented validation and toast messages for profile interactions.

* Hewitt
1. Implemented review system backend


### Database ###
* Liam
1. Database Management

* Duran
1. Updated documents and functions to be more aligned with the current sprint's demands
2. Added new functions that were necessary for this sprint

### Front-End ###
* Michael
1. Worked on details and order page

* Hewitt
1. Create review interface
2. Create review cards

*Ama
1. Created and designed show details and update details pages

* Nelson
1. Fixed UI bugs and maintained the overall stylesheets of the website

### GitHub ###
* Yoshailen
1. Created a build
2. Made a file for codecov that specifies files to ignore

* Hewitt


###  Testing ###
* Dylan 
1. Wrote tests for recommendations.js
* Liam
1. Corrected Database tests to align with new changes
2. Added new database tests for newly created functions

* Yoshailen
1. Wrote tests for profile validation
2. Adjusted registration and login files to increase coverage