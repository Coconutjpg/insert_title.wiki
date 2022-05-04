# **Requirements Analysis, Specification and Completion for Sprint 1** #

## Requirements Analysis and Specification ##

Requirements need to be documented; traceable; actionable and testable. Due to the nature of sprint 1, which served as an intro to the Scrum-Agile methodology, the acceptance tests will be done in future sprints. Thus, for now, we will focus on the requirements being traceable and actionable, as by default this serves as documentation.
The following 5 requirements were given by the customer for this sprint:
1.	A registered user must be able to log in
2.	A new user must be able to register
3.	There should be a landing/home screen
4.	There should be a minimum of 2 categories with 5 products in each
5.	The users’ passwords must be hashed for security purposes

In the sprint planning, we decided to split the project into several categories, with each member of the team choosing which category they would like to be a part of. The list of the categories and the corresponding members (in numerical order of student number) is as follows:
•	Admin: Nelson Okafor (2323965); Duran Reddy (2353785)

•	Back-end: Michael Coker (2277795); Dylan Tjabring (2302997); Ama Commey (2312836); Yoshailen Michael (2338894); Hewitt Nyambalo (2362907)

•	Database: Liam Carstens (2304903); Duran Reddy (2353785)

•	Front-End: Michael Coker (2277795); Ama Commey (2312836); Hewitt Nyambalo (2362907); Nelson Okafor (2323965)

•	GitHub: Yoshailen Michael (2338894); Hewitt Nyambalo (2362907)

•	Testing: Dylan Tjabring (2302997); Liam Carstens (2304903); Yoshailen Michael (2338894) 

It should also be noted that Ama and Dylan only joined the Front-end and Testing teams later on in the cycle as there was assistance required there.

We decided to divide the requirements into tasks based on what each team would need to do to accomplish said tasks. All these tasks were individually considered and made by each team respectively on the day of the first meeting with the client (21/03/2022). The following represents how each team split up the tasks that they created based on the relevant user story.


### Admin: (Nelson, Duran) ###

• No tasks here are related to the user stories, this role is solely used to keep track of events and items as well as the creation of the necessary documentation for each sprint.



### Back-End: (Michael, Dylan, Ama, Yoshailen, Hewitt) ###

Requirement 1: A registered user must be able to log in

> 1. User Stories:
> > 1.1 As a user, if I have an account I must be able to login in order to purchase products

> 2. Tasks:
> > 2.1 Must get the user’s entered an email address and password (US: 1.1)

> > 2.2 There must be a button/hyperlink to the login page and home page (US: 1.1)

> > 2.3 Must return the user to the home page when they successfully log in (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a registered user, when I attempt to log in with the correct details then my account should be signed in (US: 1.1)

Requirement 2: A new user must be able to register

> 1. User Stories:
> > 1.1 As a potential user, I should be able to register in order to make an account in order to make purchases

> 2. Tasks:
> > 2.1 Must get the relevant details entered by the user (first name; last name; email; password; confirm password; date of birth; mobile number) (US: 1.1)

> > 2.2 There must be a button/hyperlink to the registration page and home page (US: 1.1)

> > 2.3 Add validation tests for the entered names, password, and date of birth (no need to email as the front end covers it) (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a new user when I attempt to register with the valid details then my account should be created (US: 1.1)

Requirement 3: There should be a landing/home screen

> 1. User Stories:
> > 1.1 Given that I am a user when I attempt to access the site I will be taken to the home page as this will serve as the hub for the website

> > 1.2 Given that I am on the home page, then all products should be displayed in order to show what is able to be purchased

> 2. Tasks:

> > 2.1 There must be a button/hyperlink to the registration page and login page (US: 1.1)

> > 2.2 Show the user’s name so that they know that they are logged in (US: 1.1)

> > 2.3 All the products must be shown (US: 1.2)

> > 2.4 Must be able to sort/filter the products shown (US: 1.2)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am accessing the site when I go to the main domain for the site then I shall be greeted with the home page (US: 1.1)

> > 3.2 Given that I am on the home page when I look somewhere on the page, then I shall be able to see all products (US: 1.2)


Requirement 4: There should be a minimum of 2 categories with 5 products in each (non-functional requirement thus no user stories)

> 1. Tasks:
> > 1.1 Display the products in the right categories

> > 1.2 The filtering/sorting system must work

> > 1.3 Products must be able to be dynamically added

> 2. User Acceptance Tasks:
> > 2.1 Given that I am viewing the products when I choose to view products of a certain category then the correct products are displayed (T: 1.1)

> > 2.2 Given that I am viewing the products when I choose to sort/filter the products then the correct order of products must be used (T: 1.2)

> > 2.3 Given that I am responsible for adding products when I try to add a product, I can do it dynamically by adding it to the database (T: 1.3)

### Database: (Liam, Duran) ###
Requirement 1: A registered user must be able to log in

> 1. User Stories:
> > 1.1 As a user, if I have an account I must be able to login in order to purchase products

> 2. Tasks:
> > 2.1 Using the entered email and password, pass the correct auth token to the back-end if the details match; if the details don’t match pass an error back (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a registered user, when I attempt to log in with the correct details then my account should be signed in (US: 1.1)


Requirement 2: A new user must be able to register

> 1. User Stories:
> > 1.1 As a potential user, I should be able to register in order to make an account in order to make purchases

> 2. Tasks:
> > 2.1 Create a new user with the given data (first name; last name; email; password; date of birth; mobile number) if the entered email address does not have an account already (US: 1.1)

> > 2.2 Create a document for that user in the User Collection (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a new user when I attempt to register with the valid details then my account should be created in the database
(US: 1.1)


Requirement 4: There should be a minimum of 2 categories with 5 products in each (non-functional requirement thus no user stories)

> 1. Tasks:
> > 1.1 Create the collection for categories with the respective category documents

> > 1.2 Create a collection of products with the products having a reference to the category that they belong to

> 2. User Acceptance Tasks:
> > 2.1 Check that all the products are correctly made (T: 1.1)

Requirement 5: The users’ passwords must be hashed for security purposes (non-functional requirement thus no user stories)

> 1. Tasks:
> > 1.1 Set up Firebase's authentication system

> 2. User Acceptance Tasks:
> > 2.1 Make sure users are created here when registering as well (T: 1.1)



### Front-End: (Michael, Ama, Hewitt, Nelson) ###

Requirement 1: A registered user must be able to log in

> 1. User Stories:
> > 1.1 As a user, if I have an account I must be able to login in order to purchase products

> 2. Tasks:
> > 2.1 There must be email and password elements for the users to insert their details (US: 1.1)

> > 2.2 There must be a button to log in (US: 1.1)

> > 2.3 There must be hyperlinks to the registration and home pages (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a registered user, when I attempt to log in with the correct details then my account should be signed in (US: 1.1)


Requirement 2: A new user must be able to register

> 1. User Stories:
> > 1.1 As a potential user, I should be able to register in order to make an account in order to make purchases

> 2. Tasks:
> > 2.1 The following elements must be added so that the user can enter their details: first name; last name; email; password; confirm password; date of birth; mobile number (US: 1.1)

> > 2.2 There must be a button to register (US: 1.1)

> > 2.3 There must be hyperlinks to the login and home pages (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a new user when I attempt to register with the valid details then my account should be created (US: 1.1)

Requirement 3: There should be a landing/home screen

> 1. User Stories:
> > 1.1 Given that I am a user when I attempt to access the site I will be taken to the home page as this will serve as the hub for the website

> > 1.2 Given that I am on the home page, then all products should be displayed in order to show what is able to be purchased

> 2. Tasks:

> > 2.1 There must be a button/hyperlink to the registration page and login page (US: 1.1)

> > 2.2 Show the user’s name so that they know that they are logged in (US: 1.1)

> > 2.3 All the products must be shown (US: 1.2)


> 3. User Acceptance Tasks:
> > 3.1 Given that I am accessing the site when I go to the main domain for the site then I shall be greeted with the home page (US: 1.1)

> > 3.2 Given that I am on the home page when I look somewhere on the page, then I shall be able to see all products (US: 1.2)


### GitHub: (Yoshailen, Hewitt) ###
• No tasks here are related to the user stories, this role is solely used for software configuration management, which is a requirement of each sprint.



### Testing: (Dylan, Liam, Yoshailen): ###
• No tasks here are related to the user stories, this role is solely used to test the software and ensure that it is reliable, which is a requirement of each sprint

## Completion ##

The following is the list of all the tasks that the members of each group accomplished, including the tasks that are not related to user stories:

### Admin ###
* Nelson
1. Compiled all the minutes and updates for the daily activities completed by teammates.
2. Designed a template write-up for the Logical and development views.

* Duran
1. Created the wiki
2. Uploaded and created the System Architecture to the wiki. Used Nelson’s description for the logical and development views as a basis and created and 
  finished the rest of the wiki
3. Created and organized the Trello board and the Discord Server
4. Will compile all the scrum meetings with Nelson
5. Uploaded and created the Requirements Analysis document based on the meeting with the product owner and tasks that individual teams set up


### Back-End ###
* Michael

* Ama
1. created a backend login file to take information from the user and connect to the database
2. added password length check for validation class

* Yoshailen
1. worked on registration.js that handles registering the user
2. worked on validation.js that contains functions that are used to validate user input

* Hewitt
1. Worked on getting Card (Item) details from the database including images
2. Linked Login and Registration to the back-end functions
3. Facilitated management of the user changes



### Database ###
* Liam
1. Created team google account so team can have access to firebase project
2. Created database structure (how collections and documents are formatted)
3. Added all products (images in cloud storage) and categories with the help of Duran
4. Worked on implementing functions created by Duran in the main project, such that all functions can be imported into other Javascript files for backend use

* Duran
1. Created and tested all code (including setting up procedures for the connection to the database, as well as the authentication system) on a dummy database 
   to check that the code will work successfully (User stories 1-4)
2. Created a file full of Firebase functionality to ensure a separation of concern with members working in the back-end
3. Added the security rules for the actual database
4. Added image references to the actual database’s products
5. Met with Liam to help iron bugs with the code I made, which was not working on the actual database that he designed


### Front-End ###
* Michael
1. Designed Home Page
2. Designed Navbar

* Hewitt
1. Designed the Registration Page
2. Designed the Card Class based on Michael's concept project
3. Added greeting to the NavBar

* Nelson
1. Designed the Login Page of the website with help from Hewitt.


### GitHub ###
* Yoshailen
1. Made a release of the project

* Hewitt
1. Set up the project for others to add
2. Handled merging and pull requests that couldn't be done automatically


###  Testing ###
* Dylan
1. Created tests for validation class

* Liam
1. Worked on getting CircleCI and CodeCov to configure correctly(still to be added to main branch)
2. Installed necessary libraries to package to ensure tests run
3. Added some dummy tests as examples
4. Worked on ensuring jest library can test react projects 

