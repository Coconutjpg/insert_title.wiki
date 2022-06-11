# **Requirements Analysis, Specification, and Completion for Sprint 2** #

## Requirements Analysis and Specification ##

Requirements need to be documented; traceable; actionable and testable. In sprint 1, we focussed primarily on having the requirements be traceable and actionable. In that sprint, we gained a lot of understanding of how requirements should be designed and tested. This led to the requirements being documented; traceable; actionable and testable in this sprint. This here document hereby shows the process we used to document the current sprints requirements.

The following 5 requirements were given by the customer for this sprint:
1.	A toast message should be displayed when incorrect data is entered into defined fields
2.	A user should receive an email when they register as a form of confirmation
3.	There should be a credit system implemented
4.	There should be an implemented way to track the users' clicks (Non-functional)
5.	The user interface needs to be redesigned into something more accommodating (Non-functional)

As with the prior sprint, we decided to split the project into several categories, with each member of the team choosing which category they would like to be a part of. The list of the categories and the corresponding members is as follows:
•	Admin: Nelson Okafor (2323965); Duran Reddy (2353785)

•	Back-end: Michael Coker (2277795); Dylan Tjabring (2302997); Ama Commey (2312836); Yoshailen Michael (2338894); Hewitt Nyambalo (2362907)

•	Database: Liam Carstens (2304903); Duran Reddy (2353785)

•	Front-End: Michael Coker (2277795); Ama Commey (2312836); Hewitt Nyambalo (2362907); Nelson Okafor (2323965)

•	GitHub: Yoshailen Michael (2338894); Hewitt Nyambalo (2362907)

•	Testing: Dylan Tjabring (2302997); Liam Carstens (2304903); Yoshailen Michael (2338894) 


As with the prior sprint, the requirements were divided up into user stories; tasks, and user acceptance tasks based on the individuals in the group. All these tasks were individually considered and made by each team respectively on the day of the first meeting with the client (10/04/2022). The following represents how each team split up the requirements into their user stories; tasks and user acceptance tasks


### Admin: (Nelson, Duran) ###

• No tasks here are related to the user stories, this role is solely used to keep track of events and items as well as the creation of the necessary documentation for each sprint.



### Back-End: (Michael, Dylan, Ama, Yoshailen, Hewitt) ###
Requirement 1: A toast message should be displayed when incorrect data is entered into defined fields

> 1. User stories:
> > 1.1 As a user, when I log in then I receive a toast message stating that I logged in so that the I know that I am logged in

> > 1.2 As a user, when I fail to login then I receive a toast message saying that I failed to log in so I know that my login attempt was unsuccessful

> > 1.3 As a user, when I fail to register then I receive a toast message saying that I failed to register and why so that I know the proper data entries for each respective field

> > 1.4 As a user, when I successfully register then I receive a toast message saying that I successfully registered so that I know that account has been made

> 2. Tasks:
> > 2.1  Make a toast message for a successful login (US: 1.1)

> > 2.2 Make a toast message for an unsuccessful login (US: 1.2)

> > 2.3 Make a toast message for the unsuccessful registration including what details they got incorrect (US: 1.3)

> > 2.4 Make the toast message for a successful registration (US: 1.4)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I log in successfully then I receive a toast message stating such (US: 1.1)

> > 3.2 Given that I am a user when I log in unsuccessfully then I receive a toast message stating such (US: 1.2)

> > 3.3 Given that I am a user, when I register unsuccessfully then I receive a toast message stating what details were incorrectly entered (US: 1.3)

> > 3.4 Given that I am a user when I register successfully then I receive a toast message stating such (US: 1.4)



Requirement 2: A user should receive an email when they register as a form of confirmation

> 1. User Stories:
> > 1.1 As a user, when I register successfully, then I get an email notifying me that I have been registered so that I can be sure that no one has made an account in my name

> 2. Tasks:
> > 2.1 Create a transporter object to send emails (US: 1.1)

> > 2.2 Create a new Gmail account (US: 1.1)

> > 2.3 Create an event handler on the registration button (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I register successfully then I receive an email notifying me that I registered (US: 1.1)

Requirement 3: There should be a credit system implemented

> 1. User Stories:
> > 1.1 As a registered user, I can see my credit balance on the home screen so that I can see what I can purchase

> > 1.2 As a registered user, I can add credits to my account to be able to purchase products

> 2. Tasks:
> > 2.1 When user logs in or registers, call the getCredits function and display their credits (US: 1.1)

> > 2.2 On the cart page, add a button that is linked to the addCredits function that will addCredits to the user's account (US: 1.2)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I am logged in, the home page will display my number of credits (US: 1.1)

> > 3.2 Given that I am a user when clicking the button to add credits then credits are added to the user's account (US: 1.2)

Requirement 4: There should be an implemented way to track the users' clicks (Non-functional thus no user stories)

> 1. Tasks:
> > 1.1 When a user clicks on a product called the clicked method

> 2. User Acceptance Tasks
> > 2.1 Given I am a user, when I click on a product then my clicks variable is altered (T: 1.1)


### Database: (Liam, Duran) ###
Requirement 3:  There should be a credit system implemented

> 1. User Stories:
> > 1.1 As a user as I want to be able to add credits to my account so that I can purchase products

> > 1.2 As a user I want to be able to make orders so that I can purchase products (polish)

> > 1.3 As a user I want to be able to keep my shopping cart over sessions so that I don't have to keep adding them each time I log in (polish)

> 2. Tasks
> > 2.1 Add a credit attribute to each user (US: 1.1)

> > 2.2 Create a function to update the user's credits (US: 1.1)

> > 2.3 Add an attribute when creating a user via firebase functions to allocate them credits variable upon registration (US: 1.1)

> > 2.4 Create an order table (US: 1.2)

> > 2.5 Create a function that will allow us to write to the order table (US: 1.2)

> > 2.6 Create a function to get all the user's orders (US: 1.2)

> > 2.7 Add a method that moves items from the cart into orders upon confirming the order (US: 1.2)

> > 2.8 Add attributes to user's documents to give them a list of products (with product ids) based on what they have in their cart (US: 1.3)

> > 2.9 Add this array as an attribute in the user creation function (US: 1.3)

> > 2.10 Create a function to get all the items within a user's cart (US: 1.3)

> > 2.11 Create a function to update the user's cart (US: 1.3)

> > 2.12 Create a function to remove all items in the user's cart (US: 1.3)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I click the credit adding a button, I "received" the credits in my account (US: 1.1)

> > 3.2 Given that I am a user, I can create orders which I can then use to make a purchase (US: 1.2)

> > 3.3 Given that I am a user, when I log out or end my session, then my shopping cart should be stored in the state that I left it in (US: 1.3)

Requirement 4: There should be an implemented way to track the users' clicks (Non-functional thus no user stories)

> 1. Tasks:
> > 1.1 Add an array of products based on the last 100 clicks on products by the user as an attribute

> > 1.2 Edit the registration function to add this array as an attribute

> > 1.3 Create a function that will update this array

> 2. User Acceptance Tasks:
> > 2.1 Check that clicking on a product actually 'updates' the array of the user's last clicks (T: 1.1)

> > 2.2 Check if the fetching is accurate (T: 1.2)

> > 2.3 Check if the buffer accurately updates (T: 1.3)


### Front-End: (Michael, Ama, Hewitt, Nelson) ###

Requirement 1: A toast message should be displayed when incorrect data is entered into defined fields

> 1. User Stories:
> > 1.1 As a user, when I provide incorrect inputs, I should be indicated with highlighted fields to show what details must be corrected

> 2. Tasks:
> > 2.1 Highlight fields with incorrect input data (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given the input in my details is incorrectly entered when registering, then the appropriate input field should be highlighted in red (US: 1.1)

Requirement 3:  There should be a credit system implemented

> 1. User Stories:
> > 1.1 As a user, I can click a button to add credits to my account so that I can have the appropriate amount of products to make purchases

> 2. Tasks:
> > 2.1 Add a button to add a specified amount of credits (US: 1.1)

> 3. User Acceptance Tests:
> > 3.1 Given I am a user when I am logged in then there is a button that I can press to add credit to my account (US: 1.1)

Requirement 5: The user interface needs to be redesigned into something more accommodating (Non-functional thus no user stories)

> 1. Tasks:
> > 1.1 Change Nav Bar

> > 1.2 Add logout button

> > 1.3 Change cart button to icon

> > 1.4 Change colour scheme

> > 1.5 Implement carousel

> 2. User Acceptance Tasks:
> > 2.1 Check that all new implementations are responsive (T: 1)


### GitHub: (Yoshailen, Hewitt) ###
• No tasks here are related to the user stories, this role is solely used for software configuration management, which is a requirement of each sprint.



### Testing: (Dylan, Liam, Yoshailen): ###
• No tasks here are related to the user stories, this role is solely used to test the software and ensure that it is reliable, which is a requirement of each sprint

## Completion ##

The following is the list of all the tasks that the members of each group accomplished, including the tasks that are not related to user stories:

### Admin ###
* Nelson
1. compiled daily scrum meetings with Duran
2. Designed the Use Case Diagram of the system

* Duran
1. Added _Requirements Analysis, Specification, and Completion for Sprint 2_
2. Created Logically; Development and Physical view diagrams
3. Will compile all the daily scrum meetings with Nelson
4. Created the proof of scrum meetings document


### Back-End ###
* Michael
1. Set up an SMTP server

* Ama
  Implemented "field is required" check for the registration page in order to highlight the field when left empty.

* Yoshailen
1. Added toast messages
* Dylan
1. Manual password hashing

* Hewitt
1. Store item clicks
2. Functionality to display similar items

### Database ###
* Liam
1. Edited the structure and format of the database
2. Updated images on firebase storage

* Duran
1. Created all code that would be needed to implement the changes on the database side for this sprint
2. Edited prior code to reduce the time complexity


### Front-End ###
* Michael
1. Implemented registration notification via email 

*Ama
1. Validated registration page inputs from the front end and highlighted incorrect entries

* Hewitt
1. Created the Item page
2. Created the Cart page

* Nelson
1. Improved the UI design and styling
2. Improve color scheme.


### GitHub ###
* Yoshailen
1. Made a sprint 2 release
* Hewitt
1. General Management


###  Testing ###
* Dylan 
1. Started tests for manual password hashing

* Liam
1. Made test suite for loginUtils file
2. worked on the firebase_functions test
3. fixed circleCI and CodeCov to generate coverage correctly

* Yoshailen
1. Helped fix circleCI whenever it broke