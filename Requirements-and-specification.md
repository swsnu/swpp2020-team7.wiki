# Project name: 냉파(Naeng Pa)
#### Requirements and specification - 2020/10/17, version 1.0

## Project Abstract
People who live alone tend to order delivery foods even though the ingredients in the fridge are going bad. To solve this problem, “Cleaning out my fridge(냉장고 파먹기)” content was popular on YouTube, which is to save money and expand the space in the fridge by making quite delicious foods using the remaining ingredients. Based on this content, we are going to start a service named "냉파". Until now it has been difficult for an individual to “clean out” the fridge because he or she doesn’t know what ingredients are in the fridge and what food to cook. "냉파" would solve it by recommending recipes based on the materials registered by the user. Also, people who live alone often throw away more than half of the ingredients due to the large amount of ingredients they purchased. So, "냉파" suggests to contact their neighbors and buy or exchange food ingredients!

## Document Revision History
Rev. 1.0 2020/10/17 - initial version

## Customer
For _single-person households or students_,
<br>&nbsp;&nbsp;&nbsp;&nbsp;1.who struggle with managing ingredients in the fridge<br>&nbsp;&nbsp;&nbsp;&nbsp;2. who need a recipe for the ingredients in their own fridge<br>&nbsp;&nbsp;&nbsp;&nbsp;3. who buy too much food to eat alone

## Competitive Landscape
Compared to existing services, "냉파" has distinct target customers, which are single-person households and students who live alone. Also, we are applying machine learning to various features so that users can have more convenient/satisfactory experience when using our service. There are many simple recipe recommendation sites, but "냉파" is unique in that we added the ingredient transaction feature along with recipe recommendations.

## User Stories
### Sign up page
* Feature: __Sign up__
* Actors: A student who lives alone
* Precondition: The user is not registered.
* Trigger: The user clicks on “Sign up” button
* Scenario:
    1. The user fills up ID, password, password confirm, date of birth and email fields.
    2. The user clicks “Sign up” button.
* Exceptions:
    1. ID already exists
    2. Password and password confirm fields do not match.
    3. Date of Birth field is not written in a right format.
    4. The user does not fill in all fields except email.
* Acceptance Test:
    1. When the user fills in user information and clicks on “Sign up” button, the user should see “Set your region” page.
<br> 

* Feature: __Set your region__
* Actors: A student who lives alone
* Precondition: The user finished signing up or clicked on “Edit” button in “My information” tab of “My page”. 
* Trigger: The user clicks on “Confirm” button on “Set your region” page.
* Scenario:
    1. The user inputs users district(구) and neighborhood(동) in region input area.
    2. When the user inputs his/her neighborhood(동), the page shows the district that includes the designated neighborhood so that the user can select the region.
    3. The region that user selected is marked in the map. The user can select the range of the region by adjusting the regional range bar below the map. 
* Exceptions:
    1. The user inputs the district/neighborhood that does not exist in the map.
* Acceptance Test:
    1. When the user sets district/neighborhood, the user should see the region he/she selected marked in the map.
    2. When the user selects the range of region, the user should see the regions inside the range in the map.

### Log in page
* Feature: __Log in__
* Actors: A student who lives alone
* Precondition: The user is registered.
* Trigger: The user clicks on “Login” button.
* Scenario:
    1. The user fills in ID and password fields.
    2. The user clicks on “Login” button.
* Exceptions:
    1. The user inputs unregistered ID.
    2. Password input does not match with the registered password of the input ID.
* Acceptance Test:
    1. When the user inputs ID and password and clicks login button, the user is logged in and redirected to “My Fridge” page.

### My fridge page
* Feature: __My Fridge__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on "Add ingredient" button.
* Scenario:
    1. In “What’s in your fridge” section, the user can find and select the ingredients in his/her fridge.
    2. When the user clicks on “Add ingredient” button, the selected ingredients are added into “My fridge”.
    3. When the user clicks on “+” button of each of the ingredients in “My fridge”, those ingredients are selected as “Today’s ingredients” and be considered with priority when the recipes are recommended. Or the user can delete the chosen ingredient from “My fridge”.
    4. In “Today’s ingredient” section, the user can delete each of the ingredients from “Today’s ingredient” by clicking on “x” button.
    5. In “Today’s냉파스타” section, the user can see the users with high "냉파스타" points for certain period.
    6. In “Today’s Recipe” section, the user can see the recipes with many likes for certain period.
* Exceptions: None
* Acceptance Test:
    1. When the user clicks on “Add ingredient” button, the user should see selected ingredients in “My fridge”.

### My page
* Feature: __Chatting__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on "Chatting" tab on "My Page".
* Scenario:
    1. The page displays a preview list of chatting with other users.
    2. By clicking on one of the lists, the user can see the chatting records with the designated user.
* Exceptions: None
* Acceptance Test:
    1. When the user gets a new message, then the user should see "New" sign on the right of "Chatting" Tab.
    2. The user should see ID, profile photo, time, and content of the chatting.
<br>

* Feature: __My information__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on "My information" tab on "My Page".
* Scenario:
    1. The page displays the information of the user (name, birthday, email, region, profile photo).
    2.	When the user clicks on "Edit" button, the user can update his/her information.
    3.	When the user clicks on "Change Password" button, the user can change his/her password.
* Exceptions: None
* Acceptance Test:
    1. When the user updates his/her information, then the user should see the updated information on "My information" page.
    2. When the user updates the password, the user should log in with the changed password, and should not log in with the previous one.
<br>

* Feature: __My recipe__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on "My recipe" tab on "My Page".
* Scenario:
    1. The page displays the recipes written by the user.
    2. When the user clicks on one of the lists, the user is redirected to "Edit Recipe page".
* Exceptions: None
* Acceptance Test:
    1. When the user clicks on one of the lists, the user should see "Edit Recipe page" of the designated recipe.
<br>

* Feature: __Notification__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on "Notification" tab on "My Page".
* Scenario:
    1. The page displays the notifications of comments/likes based on the user's activities.
    2.	When the user clicks on one of the lists, the user is redirected to the page related to the designated notification.
* Exceptions:
    1. The user clicks on the notification, but the related page/comment is deleted.
* Acceptance Test:
    1. When the user clicks on one of the lists, the user should see "Edit Recipe page" of the designated recipe.
<br>

* Feature: __My recipe__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on "My recipe" tab on "My Page".
* Scenario:
    1. The page displays the recipes written by the user.
    2. When the user clicks on one of the lists, the user is redirected to "Edit Recipe page".
* Exceptions: None
* Acceptance Test:
    1. When the user clicks on one of the lists, the user should see the page related to the designated notification.

### Recipe list page
* Feature: __Find a recipe__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on “Find recipe” menu in the header.
* Scenario:
    1. The page shows the recipes recommended based on the ingredients in “My fridge”.
    2. Each of the recipes has user profile, ID, recipe name, category, time duration, likes, heart that shows whether the user liked the recipe, and image of the recipe as its feature.
    3.	On the left corner below the header, the page provides “Search” and “Category Filter” features.
    4.	On the right corner below the header, the page provides “Sorting” feature. The user can sort the recipes by registered time, clicked times, or number of likes. The page also provides “Register a recipe” button. 
* Exceptions: None
* Acceptance Test:
    1. When the user clicks on “Find recipe” menu in the header, the user should see recipes recommended based on the ingredients in “My fridge”, combined properly with the popularity of the recipes. 

### Recipe detail page
* Feature: __Show a recipe__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on one of the recipes in “Find recipe” page and redirected to “Show recipe” page.
* Scenario:
    1. On the top of the page, the user can see the image of the recipe. If there are many images, the user can see them by clicking on the arrows.
    2. Below the image, the page shows recipe name, category, profile image, ID, recipe registered date, time duration, likes, and “Setting” button. If the user is the one who wrote the recipe, he/she can edit or delete the recipe by clicking on “Setting” button.
    3. Below them, the page shows the ingredients and the detailed explanation of the recipe. The ingredients that are in “My fridge” is marked as green, otherwise as red.
    4. Below the recipe, the page recommends the posts to exchange/buy ingredients that are not in “My fridge”.
    5. On the bottom of the page, the user can write a comment, reply to a comment, or like/dislike a comment. Each of a comment has profile photo, ID, registered time, content, likes/dislikes, and “Setting” button. If the user is the one who wrote the comment, he/she can edit or delete the comment by clicking on “Setting” button.
* Exceptions:
    1. If the user has all the ingredients of the recipe, no posts are recommended.
* Acceptance Test:
    1. The user should see the details of the recipe and be able to write comments.
    2. The user should not be able to edit/delete the recipe or comments if he/she is not the writer.

### Create recipe page
* Feature: __Create a new recipe__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on "New Recipe" button.
* Scenario:
    1. When the user clicks on the "Register Recipe" button, the user will be notified, "I will automatically recommend you based on the category of food, the ingredients you need, and the name and recipe with hashtag. When you're done, please click on “Register Ingredient” button." Then the user can click “Confirm” button.
    2. The user can register the recipe name, photos, and the detailed explanation of recipe.
    3. When the user clicks on “Register Ingredient” button, the category and the ingredients of the recipe are automatically extracted by machine learning with hashtags.
    4. When the user clicks on “Back” button, the user can is redirected to “Recipe list” page.
* Exceptions:
    1. The user cannot click on "Register Ingredient" button when any of recipe name, photo or explanation input is vacant.
* Acceptance Test:
    1. When the user fills in the recipe name, recipe photo and explanation input properly, user can click on "Register Ingredient" button.

### Extract ingredient page
* Feature: __Food Ingredient, Food Category, Hashtag(based on the recipes that the user wrote)__
* Actors: A student who lives alone
* Precondition: The user registered the recipe name, photos and the explanation.
* Trigger: The user clicks on "Register Ingredient" button in “Create Recipe” page.
* Scenario:
    1. This page displays the recipe with automatically extracted food ingredients, food category, and hashtags based on the recipe written in “Create Recipe” page.
    2. When the user hovers on “Food category, ingredients, and hashtag” section, the user can see a modal that shows the automatically extracted ones. When the user clicks on that section, the user can see the modal again and edit the contents.
    > [Modal Components List]
    > - Food Category: The user can choose the food category(Korean, Chinese, etc.). The selected one is marked as orange, while others are in gray.
    > - Ingredients: Name(select box), Amount(input form)
    > - Tag: Hashtag(#)(input form)
    <br> When the user clicks on “Confirm” button on each of the modals, the revised contents are reflected to the existing page.
    3. If the user edits the explanation of the recipe, when the user clicks on “Recipe Register” button, an alert appears and says, "Recipe has changed. Would you like to do automated material extraction again?".
        1. When the user clicks on “Re-register ingredients”, then the automatic extraction based on the inputs is done again.
        2. When the user clicks on “Register Recipe” button, the recipe is created, and the user is redirected to “Recipe detail” page.
    4. When the user clicks on “Register Recipe” button, the recipe is created, and the user is redirected to “Recipe detail” page.
    5. When the user clicks on “Cancel” button, the user is redirected to “Recipe list” page.
* Exceptions:
    1. The user cannot revise the name of the recipe. 
    2. The user is not able to click on “Register Recipe” button if recipe category, name, and explanation of the recipe is empty.
* Acceptance Test:
    1. When the user clicked on “Cancel” button, the user should be redirected to “Recipe list” page. 
    2. The user is not able to click on “Register Recipe” button if recipe category, name, and explanation of the recipe is empty.
    3. When the user clicks or hovers on “Food category, ingredients, and hashtag” section, the user should see the modal and be able to edit each of the fields.

### Edit recipe page
* This page works identically as “Create Ingredient page”. Only the name of the page(“Edit”) and the name of the button(“Edit recipe”) are different. 

### Marketplace page
* Feature: __List of posts in “Marketplace” page__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on “Nearby Marketplace” menu in the header.
* Scenario:
    1. This page shows the list of posts based on the district set by the user. The preview of each post has the title, photo, district/neighborhood, price, and category(trade/exchange/share) as its feature.
    2. The user can choose either of “Buy” or “Sell” tab, so that he/she can only see the filtered posts.
    3. The user can search the posts that include the input field in the title, content, or item name.
    4. The user can filter posts by category(trade/exchange/share) or likes.
* Exceptions: None
* Acceptance Test:
    1. The user should see only the properly filtered posts when he/she applies the filter.
    2. The preview of each post should show the necessary features.

### Post detail page
* Feature: __Post Completed/Delete, Likes, Chatting__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on “Trade Completed”, “Delete”, “Like”, or “Chatting” button on the post.
* Scenario:
    1. When the user clicks on the "Trade Completed" button, the post becomes invisible to others and the user returns to the "Marketplace" page.
    2. When the user clicks on “Like” button, then the heart is colored. When the user clicks it again, the heart becomes empty.
    3. When the user clicks “Chatting” button, the user is redirected to “Chatting” tab in “My page” and the chatting room with the designated user is opened.
* Exceptions: None
* Acceptance Test:
    1. When the user clicks on the "Trade Completed" button, the corresponding post should not be visible to other users on “Marketplace” page.
    2. When the post is deleted, no user should be able to see it on the “Marketplace” page.
    3. When the user selects a “like” filter on “Marketplace” page, the user should only see posts that he/she “liked”.
    4. When “Chatting” button is clicked, a chat room with the user should be added to “Chatting” tab on My Page.

### Create post page
* Feature: __Create a post__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on “New Post” button on “Marketplace” page.
* Scenario:
    1. The user can input title, item name, photos, contents of the post. The user can choose the category among “trade/exchange/share”. The user can choose between “buy/sell”. The user can see “Register” button.
    2. When the user clicks on “Back” button, the user is redirected to “Marketplace” page.
    3. If a user clicks on “New post” button while a temporarily saved post exists, the user can continue to write the temporarily saved post.
* Exceptions:
    1. When the user did not input any of title, item name, photo, and content, did not check any of “buy/sell”, or did not check any of “trade/exchange/share”, the user is not able to click on “Register” button.
* Acceptance Test:
    1. When the "Register" button is clicked after all required contents are filled out, "Your post has been registered" alert appears, and all the users in the same district should be able to see the post on “Marketplace” page.

### Edit post page
* Feature: __Edit a post__
* Actors: A student who lives alone
* Precondition: The user is logged in.
* Trigger: The user clicks on “Edit” button on the post he/she wrote.
* Scenario:
    1. The section where the user can modify the title, item name, photo, and contents, and the “trade/exchange/share” select button, “buy/sell” checkbox, “Register” button appear as the value of the original post.
   2. When the user clicks on “Back” button, the user is redirected to the previous page.
* Exceptions:
    1. When the user did not input any of title, item name, photo, and content, did not check any of “buy/sell”, or did not check any of “trade/exchange/share”, the user is not able to click on “Register” button.
* Acceptance Test:
    1. When "Register" button is clicked after all the required contents are filled out, "Your post has been edited" alert appears, and the users should see the edited version of the post.

## User Interface Requirements
![user_interface_requuirements](https://user-images.githubusercontent.com/59638528/96373921-76317f80-11aa-11eb-91eb-ee95cd7dda97.png)