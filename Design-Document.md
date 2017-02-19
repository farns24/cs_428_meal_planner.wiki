# Product Design - Food Forecast
Matt Manhardt, Mike Farnsworth, Chris Fortuna, Raul Rodriguez, Daniel Rodriguez, Kyle Cornelison

## Purpose of Document

This document describes the design patterns used in order to fulfill the requirements of our product as defined in the project requirements document.

## Product Purpose

Food Forecast is aimed at simplifying and streamlining meal planning. People want variety in what they eat and they need a tool to help them do it. Food Forecast will allow them to find new meals to cook that fit with their preferences and abilities by search or automatically suggesting meals. A calendar is available to allow users to plan ahead and shopping lists are generated based on their planned meals to aid them in preparing for the meal.

## Front End Design

This section outlines the design of the front end for the Food Forecast application. Multiple platforms will be employed in order to reach a larger audience and provide increased usability. Currently, only Android and Web platforms have been targeted due to time constraints. It is expected that each application will aim to follow any best practices specified for the target platform. The various front end applications will be independent of each other and utilize the same back end, thus limiting dependencies while keeping data synced across platforms.

### Color Palette

In order to maintain consistency across platforms a single color palette has been designed and will be utilized by each application. The selected color palette is shown in the figure below.

![Palette](https://github.com/farns24/cs_428_meal_planner/blob/master/Design%20Doc/palette.png)


### Web App

#### Overview

We will be using the Model-View-Controller (MVC) architecture for the web app. We have chosen an MVC architecture because of its natural fit into the AngularJS framework. A conceptual map of the MVC pattern within AngularJS is shown in the figure below.

![Angular](https://github.com/farns24/cs_428_meal_planner/blob/master/Design%20Doc/angular-mvc.png)

In the MVC pattern, the user interacts with the view which changes the bound model. When the model changes the controller is notified and may perform any necessary manipulations on the model and interact with the server. AngularJS will then detect changes to the model and update the view accordingly. In our design the controller will be handling the bulk of any necessary logic and the view will be limited to logically displaying results (such as hiding/showing information). The MVC pattern will decrease dependencies between front end components, which will aid in testability.

#### Details

##### Model

The model is an objectual representation of the data within the application. In AngularJS the two-way data binding allows the view and model to be consistently synchronized as changes are made. When the user changes the model, the view will be updated and the controller will perform any logic on the new data. When new data is received from the server the controller will update the model, which will be reflected in the view. Actual creation and maintenance of the model is largely handled by the AngularJS framework.

##### View

The view’s main responsibilities are to display data from the model and provide a way for the user to interact with, and change that data. The design of the view will match that of the user interface (UI). Each "component" of the UI will have a corresponding component within the AngularJS application.

##### Controller

The controller’s main responsibilities are to perform data manipulations on the model and communicate with the server using the AngularJS’ HTTP communicators. The controller will request data from the server when components are initialized and will populate the model accordingly.

### Android

#### Overview

The android app front end design will follow the most modern google material design guidelines.
It will use a MVP (Model View Presenter) pattern and will make the corresponding calls to the back end. The UI will be a fundamental part of the app, our users will have a great experience using it. A connection to the internet will be required in order to ensure the correct functionality of the app. Third party libraries will be considered, such Picasso, Guava, OkHttp, Retrofit etc… Data structures and algorithms will be carefully selected and designed to maximize efficiency and scalability. Unit testing will help us keep the quality at its best.

##### Model

The Model represents a set of classes that describes the business logic and data. It also defines business rules for the data, how the data can be changed and manipulated. Data is received from the presenter and transforms the models into UI

##### View

It renders information to the users. The View Layer is composed of the UI Component .Xml file, Activity, fragments, Dialog. It does not have any other logic implemented.

##### Presenter

This layer performs the functionality of Controller and acts as the middle layer between the view and model layers. But unlike controller, it is not much dependent on View. View contacts the Presenter for the data to be presented. Then Presenter takes the data from the model and returns it to View in a presentable format. Presenter is a simple java class that does not contain any UI components. It just manipulates data from the model and displays it on View.

![Android](https://github.com/farns24/cs_428_meal_planner/blob/master/Design%20Doc/android-mvp.png)

## Back End Design

The back end is implemented using a python, Flask, PostgreSQL stack. The back end will essentially be following a MVP pattern where the view (or route in this case) simply receives and responds to API http requests routed to it through the Flask server.

![Back End](https://github.com/farns24/cs_428_meal_planner/blob/master/Design%20Doc/backend.png)

### Route

This is the entry point for all front end API calls. It receives raw API requests and simply passes them on to the appropriate controller methods to handle the requests and returns the response as generated by the controller. There is little to no logic in the route itself. The MVP API routes currently supported are as follows: /user/register to register a new user, /user/delete to delete an existing user, /user/login to login an existing user, /recipe/search to search for a recipe based on filters, /recipe/get to get detailed description of an individual recipe, /list/add to add a recipe to a user’s shopping list, /list/reset to reset the user’s shopping list, /list/get to get the user’s current shopping list, and /list/ingredients to get a list of all ingredients and quantities on the user’s current shopping list. The Route is only dependent on the Controller below it which it calls as needed.

### Controller

The bulk of the logic of the server is handled by the server controller. The server controller’s primary functions are to translate incoming requests, handle the logic necessary to complete the request, and prepare responses to be returned to the Route. The Controller is called by the Route each time it’s needed and in turn calls the necessary Models below in order to complete its tasks. The Controller has a separate method for each of the routes lists above. One example of the controller’s responsibilities can be seen through the user_login() method. This is called by the /user/login route above it. This method simply checks the Users model to see if the user exists, is not already logged in, and to see if the correct password has been provided to properly authenticate the user trying to log in. If all these tasks check out with the models below it the controller forms a 200 Ok response to pass back to the route, otherwise it forms a 400 error (or other appropriate error) and explains the problem, passing the explanation back to the Route. The Controller is only dependent on the Models below it which it calls to complete its tasks.

### Model

The Model is simply a collection of database access objects which represent Users, Recipes, Ingredients, Shopping Lists, and the database itself in memory. The controller users these objects to query or update the database and store results in memory. The Shopping List, Ingredient, and Recipe objects each have a to_json() method to facilitate their translation to a format appropriate for an http response. Database access information and keys are stored in the database access object which handles all authentication and manages the connection with the database. These methods allow the Controller above to be completely decoupled from which specific database technology we use if we decide to alter it at a later time. The Model is only dependent on the Database, which it needs to query and update as requested.

### Database

The database is a PostgreSQL database sitting directly on the server. The purpose of the database is to store recipes, ingredients, users, and the relationships between them. This grouping is shown in our database diagram below. Each square represents a separate table in the PostgreSQL database. Every user has a unique UID, every recipe has a unique RID, and every ingredient has a unique IID. The only relationship tables necessary for our MVP are the ingredients in recipe table, the shopping list table which links users to their current shopping list recipes, and the logged in table which stores each user’s unique login session information. Recipes and ingredients are taken from our external food API and loaded into this database.

![Database](https://github.com/farns24/cs_428_meal_planner/blob/master/Design%20Doc/database.png)

## External API

### Food2Fork API

Food2Fork has a database of recipes that can be queried based on ingredients. Food Forecast has a free licence with Food2Fork that allows us 500 requests a day. This volume should be enough for development purposes. In production, the licence will need to be upgraded.

### API Guide

The API guide for food2fork can be found [here](http://food2fork.com/about/api). Follow the guide at that link to connect to the database. Developers will need to use the API key below to use the API.

API Key: 1c8ed7b25a36292370385290e0fa6112