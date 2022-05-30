Welcome to the Coconut.jpg wiki!

For the current period, the customer has asked us to build an online marketplace, more specifically, a shopping website.

This wiki will give a current description of the product at the time, as well as a high-level outline of the software architecture and design.

# **Software Architecture** #

## High-level Outline ##

The architecture for our system to be was decided early into the design process. We decided upon a 3-tier client-server with closed layers architectural style. This made the most sense, as it fits with the business rules; given requirements and allows us to easily make changes to the individual components later on in the development cycles of future sprints if need be. Some more precise reasons why we picked this architectural style include:

1. We had an idea of what server we would be using for the software to be and knew that it would provide greater scalability; security and maintenance.

2. Due to the separation of concerns into three layers, we could allocate members to primarily focus on separate aspects of the software solution. This reduces the number of people assigned to a more significant overall task and thus reduces confusion and communication problems between members.

3. It will be easier to maintain; upgrade and test due to the separate layers.

4. There are a few layers. This reduces the complexity and reduces the chances of the system drifting into a monolithic system.

5. As the layers are closed, a significant amount of processing must be done at each layer which prevents the formation of an architectural sinkhole.



Our 3-Tier Client-Server Architectural Style can be described as follows:

1. Presentation layer: This will be used to handle the user interface and will be rendered on the user’s browser. The languages that will be used to accomplish this task are: CSS; HTML and React.

2. Application layer: This will be used to handle the logic of the system and will be run in scripts on the clients' browser to handle the requests. 
The language that would be used to accomplish this task is JavaScript and would make extensive use of the Node.js package for JavaScript.

3. Database layer: This will handle the storage and retrieval of the data from a database. The Database Management System that we decided to use is Firebase’s Firestore database. In addition, there will be another system set up and hosted on Heroku that will be responsible for storing updating, and returning data related to the machine learning part of the software. 

Our reason for making these choices can be simplified as follows:
> The reasonings behind using HTML; CSS; JavaScript and Node.js are:
 1. They are the given standard for software that will provide services that the client wants. The client requires service-providing software, thus as a compromise, we decided to use software that would be able to run on the majority of the customer’s target audiences’ devices.

2. There are enough resources online for free that will allow us to learn at a fast pace.

3. Provide all tools that we need to accomplish our tasks.

4. CSS will allow us to use the same style throughout the product thus reducing workload and will make the site more aesthetically pleasing.

5. JavaScript will allow us to make static web pages dynamic by being able to incorporate user interaction.

6. React will allow us to compile multiple JavaScript files into one, thus allowing us to use methods from different scripts without having to redefine those methods.

> The reasonings why we chose to use Firebase’s Firestore database include:

1. It’s a NoSQL database thus we can store unstructured data and handle high volumes of data.

2. The documentation related to it is informative and always up-to-date.

3. Can specify the desired location for a server.

4. Has hosting functionalities.

5. Provides additional functionalities that remove a lot of work on the application layer (i.e., user authentication and tracking).

6. Run by Google, thus we can incorporate a common platform into the app and can use their implemented analysis system.

> The reasons why we decided to use Heroku include:

1. Multitude of resources available for researching

2. Allows the hosting of multiple services that the system would require to be always on

3. Easy to use with continuous development 

***
## **4+1 Architectural View Style** ##

For this sprint, we will give a brief description of all the views of the current architecture concerning this sprint.


### Logical View ###

This view is concerning what a user will be able to experience when dealing with the software product. The following aspects of the system will be available to the user:
When the user is directed to the website, the page that they land on is the home/landing page. This will present a carousel of products as well as all current products in the database. There will also be options to sort and filter the products based on predetermined characteristics. 

If the user clicks on a product then they will be taken to a page that is used to display the product's details. These include:
1. Name
2. Brand
3. Quantity
4. Images
5. Ratings
6. Cost
7. Description
8. Category

The user is presented with hyperlinks that will take them to pages that will allow them to log in and register.
When a user registers, they need to enter the following details:
1. First name
2. Last name
3. Date of Birth
4. Email Address
5. Cellphone Number
6. Password
7. Repeated Password (validation)
Should their registration be successful, they are directed back to the home page where their name will be displayed letting them know that they are logged in.


If the user decides to log in, they are required to enter the email address and the password of their account. In the case that this is correct, they are directed back to the home page where their name will be displayed letting them know that they are logged in.
In the case that the user wants to log out, they can click the hyperlink that will sign them out, and their name will disappear, letting them know that they have successfully logged out.

If the user has logged into their account, they will be presented with the option to go to their account page. The components that will be displayed here will be:
1. Their account details -> where there will be able to change all details that they entered when they logged in
2. Their orders -> where they can view details about their orders
3. A credit option to increase the number of credits that a user has in their account

In addition to this, should a user have purchased a product before, they will be allowed to review it. Their review will affect the rating of the product and will be displayed alongside the product. The rating will consist of:
1. An optional comment
2. A score out of 5

There will also be a recommendation section that will base the recommendations on the user's past orders and their 20 most recent clicks.


### Development View ###

This view is concerning the administrative side of the product from the programmer's point of view and is used to see the decomposition of the system into components. The system is divided into the following components based on the 3-tier client-server architecture:
The user interface contains anything that the user can interact with. In this sprint the following sub-components are within this user interface:
1. Viewing the details of each product
2. Logging into the software
3. Registering as a user
4. Signing out
5. Adding products to the user's cart
6. Increasing the number of credits the user's account has
7. Creating orders
8. Adding addresses
9. Recommendations for a user
10. Rating products
11. Changing the user's details
12. Viewing the user's past orders

To do all of these things, the application layer will provide an interface with each of the subcomponents that allow those functions to be resolved. Each subcomponent in the user interface is connected to an applicable subcomponent within the application layer. These subcomponents will be the code itself that will allow the aforementioned functions to be met.
To keep track of all the changes in the data, a database was needed. The database itself will be split into multiple sub-components that will provide interfaces to all the subcomponents within the application layer component.
It is important to see that the user interface has no direct path to the database through a single API. This is a strict rule to follow as we have closed layers in our architecture to ensure the database's security.

### Process View ###

This view is mainly(and designed to be) used by system integrators for them to know the workflow and the interactions present within the system to be. Some things that the integrators can expect to occur are the following:
The database is in a state of always listening, this means that it will be active throughout the entire use of the system, even when no user is using the product. The database will then get requests from the backend when the backend is prompted to retrieve/create/update a file from the database based on user input in the front end. Some examples of these inputs are:
1. User logging in
2. User registering
3. User logging out
4. User filtering products
5. User adding items to their cart
6. User clicking products
7. User creating an order
8. User adding credits to their account
9. User changing their account details
10. User rating products

In these scenarios we can expect the following requests to be made from the back-end and their relevant responses to be received from the database:
1. User auth token is returned if they signed in with a viable account
2. User auth token is returned if their registration is successful
3. A null auth token is returned by the database to let the back-end know that the user has signed out.
4. An array of the products is returned to the back-end based on the query passed to the database.
5. A success indicator is given if a document is updated on the database, for example, a user adding credits to their account or a document being created
6. Indicators for all queries which will specify whether the request was made successfully to not

The workflow of the system was designed with the intent of being relatively simple as it would make debugging simple and easy for members of different teams to understand the way the system is meant to respond in the case of the teams being rearranged. Each of the systems works asynchronously without the need to call upon other systems. For example, the workflow of the registration system is not dependent on the workflow of the login system. Thus, all the systems are self-explanatory. This process was used to modularise the code as it would decrease the complexity and remove dependencies.

### Physical View ###

This view is to be used by the system manager and is used to describe the physical distribution and connection of components of the product.
For the current sprint and all future sprints, the website itself will be hosted by Firebase's hosting functionality and the users will be able to access the website through their compatible devices. The clients' device will have a browser in which the application will be run. This browser serves as an Execution Environment Node as the CSS; JavaScript; HTML and React files will be run on this browser. 
The clients' browser will then generate artifacts which it will send to the Firebase Firestore Database that we have set up to be located in Western Europe as it is the closest server to the majority of the client's target audience and thus will reduce any form of communication delays should we have chosen another location. 
The Firestore Database itself is a distributed database and thus the files are stored at multiple locations to preserve data security. However, when interfacing with the database, all the servers act as a single server which helps with a layer of abstraction. The database will then receive artifacts from the clients' browser and return artifacts to the client back if it is necessary.
The Heroku hosting will take place on their dedicated servers. These servers will be in a state of 'always listening' which will allow them to immediately get requests sent their way. The applications that are hosted on the servers will receive artifacts that are sent from the clients' browser and either send artifacts back or perform the task that they are required to do.

### Scenarios ###

The scenarios for this sprint are identical to the logical view, but just to summarise; in the current sprint, the user can accomplish the following tasks:
1. Login
2. Register
3. Log out
4. View the products
5. Filter and sort the products
6. View individual product
7. View the user's shopping cart
8. Add an item to the user's cart
9. Create orders
10. Add addresses
11. View account details
12. Add credits to their account
13. Changing account details
14 Writing reviews
15. Viewing their orders

## UML Diagrams ##

***

### Logical View ###

Class Diagrams

address:

![address_class_diagram](https://user-images.githubusercontent.com/92608156/171053542-62ab554d-fe67-4271-ad05-9f4f9b69b8ee.png)


database_functions:

![database_functions_class_diagram](https://user-images.githubusercontent.com/92608156/171048184-cef2a664-dfb9-46e1-bdc0-38c0b1dcf046.png)


hashing:

![hashing_class_diagram](https://user-images.githubusercontent.com/92608156/171053565-3b7a64e8-a4cc-4203-8871-28bc677877ec.png)


loginUtils

![loginUtils_class_diagram](https://user-images.githubusercontent.com/92608156/171053606-2c3661e4-3f0a-4394-86c0-903010b6ab0a.PNG)


profile_validation

![profile_validation_class_diagram](https://user-images.githubusercontent.com/92608156/171053642-97f9aca2-4bbf-4150-888b-89d5697c550f.PNG)


rating

![rating_class_diagram](https://user-images.githubusercontent.com/92608156/171053662-23996255-b6b1-4739-a8a6-f272b86619f1.PNG)


recommendations

![recommendations_class_diagram](https://user-images.githubusercontent.com/92608156/171053706-a52d3c99-6a9d-412d-8872-9ae6c75b10e5.PNG)



registration

![registration_class_diagram](https://user-images.githubusercontent.com/92608156/171053742-8c163ddf-7dfe-4965-88c2-082283a8183e.PNG)


userDetails

![userDetails_class_diagram](https://user-images.githubusercontent.com/92608156/171053767-5954fc74-60c3-4bc5-96ea-973d5c365b76.PNG)


server

![server_class_diagram](https://user-images.githubusercontent.com/92608156/169361118-ed9f5c14-3fc2-47df-89c2-1f1ddee1eb63.png)


validation

![validation_class_diagram](https://user-images.githubusercontent.com/92608156/166521428-6cfa4068-d170-4984-bb45-ff638643a78b.png)

app

![app_class_diagram](https://user-images.githubusercontent.com/92608156/169757827-f8b91b51-7343-4838-997b-75b5ca591dcb.png)

State Diagrams:

address:

![address_state_diagram](https://user-images.githubusercontent.com/92608156/171060306-fe97ece0-4393-447b-9d2b-b853c77f0ca0.PNG)


database_functions:

![database_diagrams_1](https://user-images.githubusercontent.com/92608156/170359778-fe8797e0-3bd9-4040-a1eb-1760035b8ceb.PNG)


![database_diagrams_2](https://user-images.githubusercontent.com/92608156/170359886-5e1e3eea-d281-4cc5-97a5-214b0bb4d884.PNG)


![database_diagrams_3](https://user-images.githubusercontent.com/92608156/170359919-cd880bc6-e8ac-4436-b525-08749505bb19.PNG)


![database_diagrams_4](https://user-images.githubusercontent.com/92608156/171060255-05e2c353-b3ae-4112-ab26-61473f27e3c4.PNG)


![database_diagrams_5](https://user-images.githubusercontent.com/92608156/171060270-4dac2721-417d-4ad4-95d4-87968b6d0f65.PNG)


hashing:

![hashing_state_diagram](https://user-images.githubusercontent.com/92608156/166523041-9442d367-824a-48cd-9d17-5e2eb063ab9f.PNG)

loginUtils

![loginUtils_state_diagram](https://user-images.githubusercontent.com/92608156/166523043-447d8395-b2b4-476d-a58b-8148bc682427.PNG)

profile_validation

![profile_validation_state_diagram](https://user-images.githubusercontent.com/92608156/171060343-e5d73ba6-7a5b-4a9b-ab67-2fd1140ff91c.PNG)

rating

![rating_state_diagram](https://user-images.githubusercontent.com/92608156/171060361-275adb3e-3c32-4f44-8add-77141ebb806c.PNG)

recommendations

![recommendations__diagrams_1](https://user-images.githubusercontent.com/92608156/171060375-9c01bae8-1a67-4f17-8f98-3f272a33de0c.PNG)

![recommendations__diagrams_2](https://user-images.githubusercontent.com/92608156/171060384-cd325556-6719-4f44-a19b-6880832c4ca0.PNG)

![recommendations__diagrams_3](https://user-images.githubusercontent.com/92608156/171060395-eb70dbf8-2af0-418c-a2bc-094f2922b4b5.PNG)


registration

![registration_state_diagram](https://user-images.githubusercontent.com/92608156/166523048-8f0a277d-9a80-4338-a553-752b3f1b090e.PNG)

userDetails

![userDetails_state_diagram](https://user-images.githubusercontent.com/92608156/169361253-75aa9efc-f1df-47c8-bbc1-3bffd1389c13.PNG)

validation

![validation_state_diagram](https://user-images.githubusercontent.com/92608156/166523056-53378bed-608e-4206-846d-e8a87daade78.PNG)

app

![app_state_diagram](https://user-images.githubusercontent.com/92608156/169758092-17f58e36-34b6-4243-a976-330c503057b6.PNG)


***

### Development View ###

Component Diagram

![component_diagram_sprint4](https://user-images.githubusercontent.com/92608156/171061140-5775b311-85bb-4644-973c-0913b99ff4bd.PNG)


***

### Physical View ###

Deployment Diagram

![deployment_diagram_sprint3](https://user-images.githubusercontent.com/92608156/169662348-bdf4872d-7188-4649-921c-7cc18244ca77.PNG)

### Scenarios ###

Use Case Diagram
![usecase diagram](https://user-images.githubusercontent.com/91213551/169715974-4b83ea21-0690-4540-9e88-c1835260c3ba.png)

### Process View ###
Activity Diagram

![Activitydiagram](https://user-images.githubusercontent.com/91213551/169717287-46f0f6d7-00f6-4465-a788-967aba9c8421.png)

Sequence Diagram
![SequenceDiagram](https://user-images.githubusercontent.com/91213551/169759782-9c797fc1-0475-4a6c-8978-b048596c0873.jpg)





