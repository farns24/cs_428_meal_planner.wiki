#UNDER CONSTRUCTION
#Software Requirements Specification - Food Forecast
Matt Manhardt, Mike Farnsworth, Chris Fortuna, Raul Rodriguez, Daniel Rodriguez, Kyle Cornelison

# Project Requirements
Food Forecast is an application that aids in the process of planning meals. It will allow users to search a vast database of recipes using filters to find exactly what they are looking for. They will be able to see the required ingredients, equipment, and the directions to make the meal. Food Forecast will also include an automatic meal planning feature that uses the user’s defined preferences to recommend meals. After selecting meals from the search or using the recommended meals from the program, the program will compile a combined grocery shopping list for the user. The user will be able to add reviews and upload pictures of the meals they make which will be visible to other users looking at the recipe. Users will also be able to save recipes to their account for easy access later. The application will be available on Android and as a web application. 

# User Requirements
## U - User Account
Users will be able to register for accounts with Food Forecast. Accounts allow the full feature set of Food Forecast due to the ability to save user settings and data.

### U1 - Save User Preferences
User will be able to save their preferences of ingredients to their account. The preferences that the user can save are allergy information or ingredients that they do not generally eat and the equipment that they own. This will help save the user time as they do not need to re-enter these preferences that are not likely to change frequently every time that they use the application. 

**U1.1 Preferred Ingredients** - Allows users to select ingredients that they like. Possible selections are populated based on all of the ingredients found in any recipe in the recipe database.

**U1.2 Disliked Ingredients** - Allows users to select ingredients that they dislike. Possible selections are populated based on all of the ingredients found in any recipe in the recipe database.

**U1.3 Equipment** - Allows users to select the equipment that they are able to use for cooking. Possible selections are populated based on all of the equipment required for any recipe in the recipe database.

**U1.4 Allergies** - Allows users to select ingredients that they are allergic to. This setting will hide recipes that they cannot eat. Possible selections are populated based on all of the ingredients found in any recipe in the recipe database.

### U2 - Save Recipes to User Account
When the user finds recipes that they are interested in, they have the option to save the recipe to their account. The user can view a list of all saved recipes so that they can easily find them again. 

**U2.1 Save Recipe** - User can save recipes which are then added to the user's account.

**U2.2 Saved Recipe List** - Display a list of recipes saved to the user's account.

### U3 - Other User Settings
The user will be able to manage settings for their account. Basic settings available are choosing how many meals they would like to cook per day, how many people they usually cook for and how often they prefer to go grocery shopping. Other settings are TBD.

**U3.1 Meals Each Day** - User can choose for which meals they would like to have recommendations on each day. Options are breakfast, lunch and dinner.

**U3.2 Target Serving Number** - User has option to set the default number of people they cook for. This setting affects the quantities of ingredients displayed on the shopping lists.

**U3.3 Shopping Length** - User can define how long they typically go between grocery shopping trips. This setting will affect how far in advance the app looks to generate the shopping list. 

### U4 - Upload New Recipes
The user has the ability to add recipes of their own. Uploaded recipes can be private or public, as chosen by the user. In order for the recipe to be public the user must input the measurements of each ingredient, the equipment needed and estimated preparation time using a form so that the recipe is in a format that can be added to the database.

**U4.1 Upload Recipe** - User can define a new recipe. They are required to select the ingredients needed and provide the quantity of each, the equipment needed, the directions on how to cook it and the estimated time to complete the meal.

**U4.2 Privacy** - User can choose to make uploaded recipes public or private. In order to make the recipe public, the user must also upload a photo of the prepared meal. 

## S - Search
Allowing users to easily search our database and view the recipes
### Filtered Search for Recipes
Users can search through our recipe database using many different filters. They can search for recipes including certain ingredients, excluding certain ingredients, using certain equipment and the estimated preparation time. By using any of these filters or combinations of any of the filters, users can find recipes that fit exactly to what they are looking for. Users are not required to have an account to use our search feature.
### Add Reviews to Recipes
Users can add reviews to recipes they find. They can make comments about the difficulty of preparing the meal, suggestions on how to prepare the meal, overall quality of the meal or anything else that they might find useful. Users can also upload photos of the meal that they prepared.

## P - Planning
### Meal Planning Calendar
The application has a calendar that can be used to organize and plan out meals. There are spaces on each day for the three main meals, breakfast, lunch and dinner. The user can save meals to specific days. This calendar is saved to the user’s account.

### Generate Grocery Shopping List
The application can generate a grocery shopping list for the user. This can be done by the user individually adding meals to their cart, or by the user selecting a certain period of time from their calendar. The application will generate a combined shopping list by adding the amounts of any shared ingredients among the selected meals. This shopping list will also be saved to the user’s account so that it can be accessed across different devices. Once the user has done their shopping or is otherwise done with the list, they can mark it as done and it will be removed from their account.


## A - Automatic Recommendation System
### Recommend Meals to User
The application will use the user preferences as defined above in combination with other user settings to automatically plan meals for the user. The user will have the option of accepting or rejecting each proposed meal and be able to rearrange the schedule of the meals as they see fit. The user will be able to view recommendations from the automatic meal planner up to four weeks in the future. Users are able to change how frequently meals repeat. 
