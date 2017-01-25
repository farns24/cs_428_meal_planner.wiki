# Introduction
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
* Forcast - A collection of recipes that a cook is recomended
* MealReqs - A set of requirements for each meal in the Forcast
* MealGoal - A requirement in MealReqs. Examples might be weightLoss, Vegan, try new stuff, etc.
* MealGear - A set of cooking Equiptment the user owns. Used to filter out recipes 
* FeastGroup - A group of common requirements. Each cook is assigned to a Feastgroup based on the cook's self selected MealReqs. Each time the Mealreqs change,a cook will be reassigned either to a new Feastgroup or an existing feastgroup.

### Actors
* Cooks: The end users using the food forcaster to plan meals preparing the meal

