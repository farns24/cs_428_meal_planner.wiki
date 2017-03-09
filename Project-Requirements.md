#Software Requirements Specification - Food Forecast
Matt Manhardt, Mike Farnsworth, Chris Fortuna, Raul Rodriguez, Daniel Rodriguez, Kyle Cornelison

# Project Requirements
Food Forecast is an application that aids in the process of planning meals. It will allow users to search a vast database of recipes using filters to find exactly what they are looking for. They will be able to see the required ingredients, equipment, and the directions to make the meal. Food Forecast will also include an automatic meal planning feature that uses the user’s defined preferences to recommend meals. After selecting meals from the search or using the recommended meals from the program, the program will compile a combined grocery shopping list for the user. The user will be able to add reviews and upload pictures of the meals they make which will be visible to other users looking at the recipe. Users will also be able to save recipes to their account for easy access later. The application will be available on Android and as a web application. 

# User Requirements
Requirements are as follows, with requirements beyond the Minimum Viable Product (MVP) marked with italic headings:
## U - User Account
Features to register for and modify accounts with Food Forecast. Accounts allow the full feature set of Food Forecast due to the ability to save user settings and data.


### U1 - User Actions
**U1.1 Register Account** - Allows users to create an account.

**U1.2 Sign In** - Allows users to sign in to the service and begin a session.

**U1.3 Sign Out** - Allows users to end their current session.

### U2 - User Preferences
User will be able to save their preferences of ingredients to their account. The preferences that the user can save are allergy information or ingredients that they do not generally eat and the equipment that they own. This will help save the user time as they do not need to re-enter these preferences that are not likely to change frequently every time that they use the application. 

**U2.1 Preferred Ingredients** - Allows users to select ingredients that they like. Possible selections are populated based on all of the ingredients found in any recipe in the recipe database.

**U2.2 Disliked Ingredients** - Allows users to select ingredients that they dislike. Possible selections are populated based on all of the ingredients found in any recipe in the recipe database.

**U2.3 Equipment** - Allows users to select the equipment that they are able to use for cooking. Possible selections are populated based on all of the equipment required for any recipe in the recipe database.

_**U2.4 Allergies**_ - Allows users to select ingredients that they are allergic to. This setting will hide recipes that they cannot eat. Possible selections are populated based on all of the ingredients found in any recipe in the recipe database.

### U3 - Save Recipes to User Account
When the user finds recipes that they are interested in, they have the option to save the recipe to their account. The user can view a list of all saved recipes so that they can easily find them again. 

**U3.1 Save Recipe** - User can save recipes which are then added to the user's account.

**U3.2 Saved Recipe List** - Display a list of recipes saved to the user's account.

_**U3.3 Try Later List**_ - Allows users to add recipes they have not yet tried so that they are easy to find later and do not get forgotten.

### U4 - Other User Settings
The user will be able to manage settings for their account. Basic settings available are choosing how many meals they would like to cook per day, how many people they usually cook for and how often they prefer to go grocery shopping. Other settings are TBD.

**U4.1 Meals Each Day** - User can choose for which meals they would like to have recommendations on each day. Options are breakfast, lunch and dinner.

**U4.2 Recipe Repeat Interval:** User defines the minimum number of days required between repetitions of the same recipe by the recommendation system.

_**U4.3 Target Serving Number**_ - User has option to set the default number of people they cook for. This setting affects the quantities of ingredients displayed on the shopping lists.

_**U4.4 Shopping Interval**_ - User can define how long they typically go between grocery shopping trips. This setting will affect how far in advance the app looks to generate the shopping list. 

### U5 - Upload New Recipes
The user has the ability to add recipes of their own. Uploaded recipes can be private or public, as chosen by the user. In order for the recipe to be public the user must input the measurements of each ingredient, the equipment needed and estimated preparation time using a form so that the recipe is in a format that can be added to the database.

**U5.1 Upload Recipe** - User can define a new recipe. They are required to select the ingredients needed and provide the quantity of each, the equipment needed, the directions on how to cook it and the estimated time to complete the meal.

**U5.2 Privacy** - User can choose to make uploaded recipes public or private. In order to make the recipe public, the user must also upload a photo of the prepared meal. 

## S - Search
Features allowing users to easily search our database and view the recipes.
### S1 - Filtered Search for Recipes
Core searching functionality of Food Forecast. Users can search through our recipe database using many different filters. They can search for recipes including certain ingredients, excluding certain ingredients, using certain equipment and the estimated preparation time. Users are not required to have an account to use our search feature.

**S1.1 Filters** - Allow user to refine their search by using filters for ingredients to include or exclude, equipment and preparation time. The ingredients, equipment and time filters are populated based on the data in the database.

**S1.2 Clear All** - Users can choose to remove all filters from their current search.

**S1.3 Use User Preferences** - If the user is logged in, they can choose to load the filters that match their saved preferences. 

_**S1.4 Search Based on Owned Ingredients**_ - Allows the user to select ingredients that they have using the filters (S1.1) and results will be recipes that could be made with only those ingredients.

### S2 - Display Search Results
Shows a list of recipes that match the chosen filters for their search.

**S2.1 List Matches** - Matching recipes are show in a list. Only the brief description of the meal is shown with a small picture, but the recipe can be selected that brings the user to the page detailing the recipe.

_**S2.2 Sort Search Results**_ - Allows the user to sort the results of the search by name or preparation time. Other sorting metrics TBD.

### S3 Recipe Display
Displaying all of the details of a recipe.

**S3.1 Recipe Display** - The main recipe page shows the complete recipe: ingredients, equipment and directions accompanied by a large picture of the meal. On this page the user has the options to save the recipe to their account and to add it to their shopping list.

**S3.2 Add Reviews to Recipes** - Users can add reviews to recipes they find. They can make comments about the difficulty of preparing the meal, suggestions on how to prepare the meal, overall quality of the meal or anything else that they might find useful.

**S3.3 Upload Photo** - Users can upload a photo of the meal that they prepared.

_**S3.4 Save to PDF/Print**_ - Users can save a copy of the recipe for out of app viewing and sharing.

_**S3.5 Difficulty Rating**_ - Shows a rating of the difficulty of the recipe on a scale from 1 to 5. Users that have cooked the recipe can rate the recipe, which will affect the overall score for the recipe.

_**S3.6 Estimated Cost for Meal**_ - Calculates and displays an estimated cost for preparing the recipe.

## P - Planning
Features that assist the user in planning meals.
### P1 - Meal Planning Calendar
The application has a calendar that can be used to organize and plan out meals. There are spaces on each day for the three main meals, breakfast, lunch and dinner. The user can save meals to specific days. This calendar is saved to the user’s account.

**P1.1 Four Week View** - Users see a four week view of their calendar. In this view, each day displays only the names of the recipes planned for each meal. By clicking on the day, Users can see more details and have the option to add recipes to any unplanned meals. 

**P1.2 One Week View** - Users see a one week view of their calendar. In this view, each day is represented as a column with each row being a meal. By clicking on the meal, the user is brought to the recipe page.

**P1.3 Day Modal** - When at the four week view and clicking on a day, a modal is displayed that shows summaries of each planned meal for that day. Users can click on the recipe names to go to the recipe page.

### P2 - Generate Grocery Shopping List
The application generates a grocery shopping list. This can be done by the user individually adding meals to their cart, or by the user selecting a certain period of time from their calendar if meals are planned. The application will generate a combined shopping list by adding the amounts of any shared ingredients among the selected meals. This shopping list will also be saved to the user’s account so that it can be accessed across different devices. Once the user has done their shopping or is otherwise done with the list, they can mark it as done and it will be removed from their account.

**P2.1 Add Recipes to Shopping List** - From a recipe page, users can add that recipe to their current shopping list. 

**P2.2 Save Shopping List to Account** - Saves the recipe to the user's account so that it can be viewed or edited later.

**P2.3 Clear Shopping List** - From the Shopping List view, users can mark a shopping list as complete which deletes the list.

**P2.4 Generate Shopping List from Calendar** - User can select days from their Meal Planning Calendar (P1) to generate a shopping list. This takes into account the user's settings for Target Serving Number (U4.2). 

_**P2.5 Automatic Shopping Lists**_ - The application uses the user's setting for Shopping Interval (U4.3) and Target Serving Number (U4.2) and automatically generates the shopping list for all meals saved in the Meal Planning Calendar (P1). 

_**P2.6 Download Shopping List**_ - Download the shopping list for offline viewing in the app.

## A - Automatic Recommendation System
Features that enable the recommendation system.
### A1 - Recommend Meals to User
The application will use the user preferences as defined above in combination with other user settings to automatically recommend meals for the user for up to four weeks in the future. The user will have the option of rejecting each proposed meal and be able to rearrange the schedule of the meals as they see fit.

**A1.1 Automatic Recommendations** - The app fills the user's calendar with recipes that fit with the user's preferences (U2) for four weeks in advance. The system uses the user's Recipe Repeat Interval (U4.4) to make sure recipes are repeated according to the user's liking.

**A1.2 Reject Recommendations** - Recommended recipes are displayed on the user's Meal Planning Calendar (P1). When viewing the meals planned for a specific day, either in the One Week View (P1.2) or in the Day Modal (P1.3), the user can choose to reject the planned recipe for that day or permanently. The rejected recipe will then be removed from the calendar and, if rejected permanently, will be marked so that it will not be recommended for that user again in the future. The user can choose a recipe or let the system recommend a new recipe to fill the spot on the calendar. 

**A1.3 Rearrange Meals** - Instead of rejecting a recommendation, the user will be able to move the recommendation to a different day and meal. The recipe will appear at the newly assigned day and meal, and the previous day and meal can be filled with a user choice or receive a new recommendation. 