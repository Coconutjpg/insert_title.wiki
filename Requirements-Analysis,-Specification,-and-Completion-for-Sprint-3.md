# **Requirements Analysis, Specification, and Completion for Sprint 3** #

## Requirements Analysis and Specification ##

Requirements need to be documented; traceable; actionable and testable. In sprint 1, we focussed primarily on having the requirements be traceable and actionable. In this sprint, we went in with the knowledge to accomplish most tasks that were of the same nature as prior tasks, however, significant research would have to be placed into providing new functionalities that were requested by the product owner. This led to the documented; traceable; actionable, and testable requirements in this sprint. This document hereby shows the process we used to document the current sprints requirements.

The following 5 requirements were given by the customer for this sprint:
1.	A user should be presented with recommendations of products that they would most likely like to purchase (must not include orders that they have already purchased)
2.	There should now be a multitude of products for the user to purchase (100±)
3.	There should be a way to see and track the purchases that a user has made
4.	There should be changes to the credit system. The user should be given 100 000 upon registration and to add more they should do it from their profile page
5.	There should be changes to the checkout system. The order must have an address; the user can add items to their cart without being logged in

As with the prior sprint, we decided to split the project into several categories, with each member of the team choosing which category they would like to be a part of. The list of the categories and the corresponding members is as follows:
•	Admin: Nelson Okafor (2323965); Duran Reddy (2353785)

•	Back-end: Michael Coker (2277795); Dylan Tjabring (2302997); Ama Commey (2312836); Yoshailen Michael (2338894); Hewitt Nyambalo (2362907)

•	Database: Liam Carstens (2304903); Duran Reddy (2353785)

•	Front-End: Michael Coker (2277795); Ama Commey (2312836); Hewitt Nyambalo (2362907); Nelson Okafor (2323965)

•	GitHub: Yoshailen Michael (2338894); Hewitt Nyambalo (2362907)

•	Testing: Dylan Tjabring (2302997); Liam Carstens (2304903); Yoshailen Michael (2338894) 


As with the prior sprint, the requirements were divided up into user stories; tasks, and user acceptance tasks based on the individuals in the group. All these tasks were individually considered and made by each team respectively on the first day that was agreed upon to start the sprint (11/05/2022). The following represents how each team split up the requirements into their user stories; tasks and user acceptance tasks


### Admin: (Nelson, Duran) ###

• No tasks here are related to the user stories, this role is solely used to keep track of events and items as well as the creation of the necessary documentation for each sprint.



### Back-End: (Michael, Dylan, Ama, Yoshailen, Hewitt) ###

Requirement 1: A user should be presented with recommendations of products that they would most likely like to purchase (must not include orders that they have already purchased)

> 1. User stories:
> > 1.1 As a user, I am recommended similar products to purchase so that I am more likely to find products that I want to buy

> 2. Tasks:
> > 2.1  Use K means to cluster users based on their last 20 clicks (US: 1.1)

> > 2.2 Update clusters on change to latest clicks (US: 1.1)

> > 2.3 Recommend based on which cluster they are in (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I look at the home page or product page, then I am given recommendations on products that I think I may like (US: 1.1)

Requirement 2: There should now be a multitude of products for the user to purchase (100±)

> 1. User Stories:
> > 1.1 As a user, when I view the home page, there should be a carousel that will represent the different categories, that when pressed will take you to the product page for each category so that we can display the products in a more user-friendly manner

> 2. Tasks:
> > 2.1 Implement on click methods to take you to the necessary page (US: 1.1)

> > 2.2 Get the items from the database to display on the page (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I click on a category in the carousel then I will be taken to the product page for that category (US: 1.1)

Requirement 4: There should be changes to the credit system. The user should be given 100 000 upon registration and to add more they should do it from their profile page

> 1. User Stories:
> > 1.1 As a registered user, when I am on my profile I can click a button to add credits to my account so that I can purchase more products

> 2. Tasks:
> > 2.1 Take in how many credits they want (US: 1.1)

> > 2.2  Add the credits to the account upon pressing the confirmation button (US: 1.1)

> > 2.3 Validate the number that they entered (US: 1.1)

> > 2.4 Add a toast message saying that the credits were added to their account (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I press the button to add credits to my account, then the specified amount of credits is added to my account (US: 1.1)


Requirement 5: There should be changes to the checkout system. The order must have an address; the user can add items to their cart without being logged in

> 1. User Stories:
> > 1.1 As a registered user, I can create multiple addresses to send my deliveries to such that the delivery goes to the address that I want it to go to

> > 1.2 As a user, I can add items to my cart without logging in, to keep myself engaged/ so that I know if I want to purchase from the site before I make an account

> 2. Tasks:
> > 2.1 To add an address, get the data that they inputted (US: 1.1)

> > 2.2 Validate their address using the Google Maps API (US: 1.1)

> > 2.3 Call method to get all the user's addresses (US: 1.1)

> > 2.4 Use a cookie implementation to do this (US: 1.2)

> > 2.5 Call the addToCart method on products when they register (US: 1.2)

> > 2.6 Toast Message about Cookie implementation (US: 1.2)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user, when I try to check out then I have the option to choose between my list of predefined addresses or add a new one (US: 1.1)

> > 3.2 Given that I am a user that is not logged in, when I populate a cart with products and reload a site, then I retain access to that cart (on the same device) (US: 2.1)


### Database: (Liam, Duran) ###

Requirement 1: A user should be presented with recommendations of products that they would most likely like to purchase (must not include orders that they have already purchased) (Non-functional requirement for databases)

> 1. Tasks:
> > 1.1 Change the click format to store the time that each click was done at

> > 1.2 Change max clicks to 20

> 2. User Acceptance Tasks (just for testers):
> > 2.1 Check that the recommendations are based on the 20 most recent user clicks (T: 1.1)

> > 2.2 Check that the recommendations are based on the 3 most recent orders (T: 1.2)

Requirement 2: There should now be a multitude of products for the user to purchase (100±)

> 1. User Stories:
> > 1.1 As a user, when I access the site, there must be a plethora of products available so that I am more likely to purchase from the website

> 2. Tasks:
> > 2.1 Add 100 products (US: 1.1)

> > 2.2 10 products for each category (Graphics cards, monitors, keyboards, mouses, CPU, RAM, Storage, PSU, Chasis, Fans) (2 or more images in png format if possible) (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I view the products on the site, then I will see the wide variety of the products available for purchase (US: 1.1)

Requirement 3: There should be a way to see and track the purchases that a user has made

> 1. User Stories:
> > 1.1 As a user when I view my orders, then I can see what stage the order is currently in so that I can track it

> 2. Tasks:
> > 2.1 Create an update function to the order's status (US: 1.1)

> > 2.2 Update getOrders method to use user_orders in order reduce complexity (US: 1.1)

> > 2.3 Change orders table to not include order_user_email (US: 1.1)

> > 2.4 Change user docs to have an array that stores all their order ids (US: 1.1)

> 3. User Acceptance Tests:
> > 3.1 Given that I am a user, when I view my orders page, then I can see the progress of each of my orders (based on the current progression) (US: 1.1)

Requirement 4: There should be changes to the credit system. The user should be given 100 000 upon registration and to add more they should do it from their profile page

> 1. User Stories:
> > 1.1 As a user when I create an account I should be given 100 000 credits so that I can make immediate purchases without needing to add credits

> 2. Tasks:
> > 2.1 Change credit allocation to 100 000 on user creation (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a new user, when after I create my account then I should have a credit balance of 100 000 (US: 1.1)


Requirement 5: There should be changes to the checkout system. The order must have an address; the user can add items to their cart without being logged in

> 1. User Stories:
> > 1.1 As a user, when I try to make an order, I will be presented with the option of where I want to deliver my order so that delivery to the wrong address does not occur


> 2. Tasks:
> > 2.1 Create an address collection (US: 1.1)

> > 2.2 Addresses should have the following attributes: Number, Street, Suburb, City, Province, Area Code (US: 1.1)

> > 2.3 Append users' documents to include an array of all their addresses (not needed as we are going to rewipe the database) (US: 1.1)

> > 2.4 Update all current user functions (US: 1.1)

> > 2.5 Add all necessary functions to use the address feature (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user, when I try to make an order, then I will be presented with the option to either use an existing address or create a new address to deliver my package to (US: 1.1)

### Front-End: (Michael, Ama, Hewitt, Nelson) ###

Requirement 1: A user should be presented with recommendations of products that they would most likely like to purchase (must not include orders that they have already purchased)

> 1. User stories:
> > 1.1 1. As a user, when I go to the home page, there will be a bunch of product recommendations that will allow me to find products that I want way easier

> > 1.2 As a user, when I go to the product page, there will be a bunch of product recommendations that will allow me to find products that I want way easier

> 2. Tasks:
> > 2.1 Create the component on the home page to display recommendations (US: 1.1)

> > 2.2 Use the same component created above to display recommendations on the product page (US: 1.2)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user when I go to the home screen, then I will see product recommendations for me (US: 1.1)

> > 3.2 Given that I am a user when I go to the product screen, then I will see product recommendations for me (US: 1.2)

Requirement 2: There should now be a multitude of products for the user to purchase (100±)

> 1. User Stories:
> > 1.1 As a user, I will be able to find products of the same category on one page so that I can find the product that I am looking for easier

> 2. Tasks:
> > 2.1 Create the category page (US: 1.1)

> > 2.2 Get the items from the database to display on the page (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user, when I am on a category page, then all items of that category will be visible (US: 1.1)

Requirement 4: There should be changes to the credit system. The user should be given 100 000 upon registration and to add more they should do it from their profile page

> 1. User Stories:
> > 1.1 As a user, I have my profile page so that I can see all necessary data that the site stores about me

> > 1.2 As a user, I can add credits to my account from my home page so that I can purchase more products

> 2. Tasks:
> > 2.1 Implement tab view (US: 1.1)

> > 2.2 Details (US: 1.1)

> > 2.3 Orders (US: 1.1)

> > 2.4 Logout/Switch Users (US: 1.1)

> > 2.5 Add a circle at the end of the navbar to take the user to their profile (US: 1.1)

> > 2.6 Credit amount (US: 1.2)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a registered user when I am logged in then I have the option to go to my profile page (US: 1.1)

> > 3.2 Given that I am a registered user, when I am logged in and go to the add credits option on my profile page, then I can add credits to my account (US: 1.2)

Requirement 5: There should be changes to the checkout system. The order must have an address; the user can add items to their cart without being logged in

> 1. User Stories:
> > 1.1 As a user, when I try to make an order, I will be presented with the option of where I want to deliver my order so that delivery to the wrong address does not occur

> 2. Tasks:
> > 2.1 Create an address component to display each address (US: 1.1)

> > 2.2 Create a loop to display components with addresses (US: 1.1)

> > 2.3  Create an add address screen (US: 1.1)

> 3. User Acceptance Tasks:
> > 3.1 Given that I am a user, when I try to make an order, then I will be presented with the option to either use an existing address or create a new address to deliver my package to (US: 1.1)


### GitHub: (Yoshailen, Hewitt) ###
• No tasks here are related to the user stories, this role is solely used for software configuration management, which is a requirement of each sprint.



### Testing: (Dylan, Liam, Yoshailen): ###
• No tasks here are related to the user stories, this role is solely used to test the software and ensure that it is reliable, which is a requirement of each sprint

## Completion ##

The following is the list of all the tasks that the members of each group accomplished, including the tasks that are not related to user stories:

### Admin ###
* Nelson
1. Updated the use case diagrams and drew the Activity and Sequence diagrams
2. Compiled scrum meetings with Duran


* Duran
1. Added _Requirements Analysis, Specification, and Completion for Sprint 3_
2. Updated Logical; Development and Physical view diagrams and system architecture explanations
3. Will compile all scrum meetings with Nelson
4. Created the proof of scrum meetings document


### Back-End ###
* Michael
1. Added button to increase users balance
2. Baked cookies

* Ama

* Yoshailen
1. Added address verification using google maps geocoding api
* Dylan
1. Hosted python script on heroku for ML clustering

* Hewitt
1. Recommendations backend (Clustering) with Dylan
2. Order Creation


### Database ###
* Liam
1. Added half of the new products
2. Corrected original images so they are transparent 

* Duran
1. Added half of the new products
2. Updated older functions to be more in line with the current sprint
3. Implemented address functionality
4. Updated functions for better testing

### Front-End ###
* Michael
1. Implemented carousel with Hewitt
2. Worked on the profile page with Ama
3. Worked on styling with Nelson

*Ama
1. Validated the amount a user can add to their credits (from the front end)
2. Worked on the profile page with Michael

* Hewitt
1. Suggestions with Nelson
2. Address Form
3. Address Selection on Checkout
4. Carousel with Michael


* Nelson
1. Implemented the suggestion of products with Hewitt
2. Made further improvements to the UI of the system


### GitHub ###
* Yoshailen
1. Made a release for Sprint 3
* Hewitt
1. General Support



###  Testing ###
* Dylan 
1. Made tests for hashing.js
2. Extended tests for loginUtils.js
3. Made tests for registration.js

* Liam
1. Made Tests for database_functions.js

* Yoshailen
1. Made tests for database_functions
2. Helped fix CircleCI errors