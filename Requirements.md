# Introduction
Everyone needs food to live. Our quest is to make a Meal Planning App for everyone. 

## Terms and Definitions
### System
* FMA - Forcaster Mobile Application. Mobile front end to Food Forecaster service. Ios and Android support.
* FWA - Forcaster Web Application. Web front end to Food Forecaster Service.
* FWS - Forcaster Web Server. Performs back end logic for FWA. Interacts with FMPS API for data.
* FMPS - Forcast Menu Preparation Server. Back end to Food Forecaster Service.
* RRMS - Recipe Retrieval Micro Service. A background service that pulls Recipes from external database and assigns them to a FeastGroup.
* FAMS - FeastGroup Alignment Micro Service. A background service that takes recipes asigned to a feastgroup and aligns them into DailyMealPlan.

### Data Model
* DailyMealPlan - A set of breakfast, lunch, and dinner recipes that meet the MealReqs.
* MealForcast - A collection of DailyMealPlans spanning a week that a cook is recomended.
* MealReqs - A set of requirements for each meal in the Forcast
* MealGoal - A requirement in MealReqs. Examples might be weightLoss, Vegan, try new stuff, etc.
* MealGear - A set of cooking Equiptment the user owns. Used to filter out recipes 
* FeastGroup - A group of common requirements. Each cook is assigned to a Feastgroup based on the cook's self selected MealReqs. Each time the Mealreqs change,a cook will be reassigned either to a new Feastgroup or an existing feastgroup.
* ShoppingList - a list of ingredients required for a Meal Forcast.

### Actors
* Cooks: The end users using the food forcaster to plan meals preparing the meal

# Target Audiences
Although everyone needs food to live, many people aproach food differently. Each person has their own style of eating, but most people have similar goals when planning a meal. 

 People may want to eat things that:
* taste good
* can be prepared quickly
* Transport easily 
* are inexpensive
* don't have meat, eggs, dairy, or any other ingredient.
* contain whole ingredients.
* are low or high calorie
* can be prepared with equipment on hand.

Some long term goals people may have with food choices include:
* Maximize personal satisfaction.
* Lose or gain weight.
* save on groceries.
* Adhere to a religious or philosophical standard.

Food Forcast is targeted to people who have those goals.

# User Expirience

## Signing up
with email, facebook, or Google.

## set MealReqs
A cook should be able to 


