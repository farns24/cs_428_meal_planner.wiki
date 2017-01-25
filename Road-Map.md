# 1.0.0 - Filtered Search
Version 1.0 will allow users to browse through the results of searches. Each result that does not match the user's MealReqs will automatically be filtered out. Users will be able to set and edit the settings of their MealReqs

## FMA and FWA
Allow Users to:
* Create account: Login with email, facebook, or Google
* Edit MealReqs Settings
* Search for recipes (Mismatches fitlered out)
* Manually enter recipes

## FRMS
Allows Admins to 
* Grant admin status to other users

Performs backend logic for:
* Storing and serving user account information
* Store manually entered recipes

#2.0.0 - Add Recipe Seeking Micro services

## FRMS
*Add micro service to periodically (every 5 minutes or so) pull 50 new recipes and assign them to all applicable FeastGroups.
*Add micro service to periodically (every 5 minutes or so), create DailyMealPlans for randomly selected feastGroups. 
*Add Api endpoint that returns a list of DailyMealPlans associated with a FeastGroup.

##FWA and FMAs
* Allow user to view Proposed meals. 
* Allow user to select Proposed meals and extract a ingredients list from it. 

#3.0.0 - Add ratings and profiles to app

##FWA and FMA
* Allows users to create and join CookComunities. (ie. The San Jose Vegetarian Group).
* Allow users to rate DailyMealCombinations and MealForcasts.

##FRMS
* Stores CookComunities
* Uses CookComunity membership as a way to find likely meal combinations.
* Add Microservice to find FeastGroups with few DailyMealPlans. Have it send a message to RRMS to search specifically for those recipes.