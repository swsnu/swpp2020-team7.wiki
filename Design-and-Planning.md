# Project name: 냉파(Naeng Pa)
#### Design and Planning - 2020/10/31, version 1.0

## System Architecture
![System_Architecture](https://user-images.githubusercontent.com/59638528/97799099-20aba700-1c6f-11eb-88d6-9884c9cceed1.png)
## Model
![Model](https://user-images.githubusercontent.com/59638528/97799110-39b45800-1c6f-11eb-86ec-031ec5a5e958.png)
## View
**1. Sign up page (‘/signup’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/SignUp.png" width="50%">

+ Sign up.
+ If the user inputs “name”, “id”, “password”, “date of birth”, “e-mail” and clicks on “Sign Up” button, the user is redirected to “Regional Setting” page.
       
**2. Regional Setting page (‘/regional-setting’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/RegionalSetting.png" width="50%">

+ Set the range of region.
+ If the user inputs his/her neighborhood(동), the page shows the district that includes the designated neighborhood so that the user can select the region.
+ The region that user selected is marked in the map. The user can select the range of the region by adjusting the regional range bar below the map.
+ If the user clicks on “Confirm” button, the user is redirected to “My fridge” page.
      
**3. Log in page (‘/login’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/Login.png" width="50%">

+ Log in (for the registered user only).
+ If the user inputs the valid “id”, “password’ and clicks on “Login” button, the user is redirected to “My fridge” page.
       
**4. My fridge page (‘/fridge’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/Fridge.png" width="50%">
 
+ Manage my fridge and check out “Today’s Recipe” & “Today’s 냉파스타”.
+ In “What’s in my fridge” section, the user can find and select the ingredients in his/her fridge.
+ If the user clicks on “Add ingredient” button, the selected ingredients are added into “My fridge”.
+ If the user clicks on “+” button in “Today’s ingredient” section, the user can select the ingredients in his/her fridge as “Today’s ingredients”. Those that are selected are considered with priority when the recipes are recommended. Or the user can delete the chosen ingredient from “My fridge”. Also, the user can delete each of the ingredients from “Today’s ingredient” by clicking on “x” button.
+ In “Today’s 냉파스타” section, the user can see the users with high "냉파스타" points for certain period.
+ In “Today’s Recipe” section, the user can see the recipes with many likes for certain period.
       
**5. My information page (‘/@:username/info’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/UserInfo.png" width="50%">

+ Show the user information.
+ This page can be accessed by clicking on “My Page” button in the header, or “My Information” tab on “My Page” page.
+  The user information includes username, profile image, email, date of birth, and region.
+ If the user clicks on "Edit" button, the user can update his/her information.
+ If the user clicks on "Change Password" button, the user can change his/her password.
       
**6. Edit my information page (‘/@:username/edit’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/EditUserInfo.png" width="50%">

+ Edit the user information.
+ If the user clicks on “Confirm” button, the updated information is reflected, and the user is redirected to “My Information” page.
       
**7. Change password page (‘/@:username/password’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/ChangePassword.png" width="50%"> 

+ Change the user’s password.
+ If the user clicks on “Confirm” button, the updated password is reflected, and the user is redirected to “My Information” page.
      
**8. My recipe page (‘/@:username/recipe’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/UserRecipe.png" width="50%">

+ Show the recipes written by the user.
+ This page can be accessed by clicking on “My Recipe” tab on “My page” page.
+ If the user clicks on one of the recipe lists, the user is redirected to "Edit Recipe” page.
       
**9. My notification page (‘/notifications’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/UserNotification.png" width="50%">

+ Show the notifications of comments/likes based on the user’s activities.
+ This page can be accessed by clicking on “Notification” icon(button) in the header, or “My Notification” tab on “My Page” page.
+  If the user clicks on one of the notification lists, the user is redirected to the page related to the designated notification.
       
**10. My chatroom list page (‘/chatrooms’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/ChatRoomList.png" width="50%">

+ Show the chatroom lists of the user.
+ This page can be accessed by clicking on “My Chatroom List” tab on “My page” page.
+ If the user clicks on one of the chatroom lists, the user is redirected to “My Chat Detail” page, which shows the chatroom with the designated user.
       
**11. My chat detail page (‘/chatrooms/:id’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/ChatDetail.png" width="50%">

+ Show the user’s chatting records with the other user.
+ If the user inputs a message and clicks on “Send” button, the user can send a new message.
+ If the user clicks on “Back” button, the user is redirected to “My Chatroom List” page.
        
**12. Recipe List page(‘/recipes’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/ChatDetail.png" width="50%">

+ Show the recipes.
+ This page can be accessed by clicking on "Find Recipes" button in the header.
+ This page provides “Sorting” Feature. The user can sort the recipes by “registered time”, “clicked times”, or “number of likes”. 
+ This page provides “Search” and “Category Filter” Feature. The user can search the recipes or filter the recipes by category(Korean, Western, Chinese, etc.) 
+  If the user clicks on “Create a recipe” button, the user is redirected to “Create Recipe” page.
+  If the user clicks on one of the recipes on the page, the user is redirected to “Recipe Detail” page.
        
**13. Recipe Detail page(‘/recipes/:id’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/RecipeDetail.png" width="50%">

+ Show the recipe detail.
+ On the top of the page, the user can see the image of the recipe. If there are many images, the user can see them by clicking on the arrows.
+ Below the image, the page shows recipe name, category, profile image, ID, recipe registered date, time duration, likes, and “Setting” button. If the user is the one who wrote the recipe, he/she can edit or delete the recipe by clicking on “Setting” button.
+ Below them, the page shows the ingredients and the detailed explanation of the recipe. The ingredients that are in “My fridge” is marked as green, otherwise as red.
+ Below the recipe, the page recommends the posts to exchange/buy ingredients that are not in “My fridge”.
+ On the bottom of the page, the user can write a comment, reply to a comment, or like/dislike a comment. Each of a comment has profile photo, ID, registered time, content, likes/dislikes, and “Setting” button. If the user is the one who wrote the comment, he/she can edit or delete the comment by clicking on “Setting” button.
        
**14. Create recipe page (‘/recipes/create’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/CreateRecipe.png" width="50%">

+ Create a new recipe.
+ This page can be accessed by clicking on “Create Recipe” button on “Recipe List” page.
+ The user inputs “food name”, “recipe images” and “food images”.
+  If the user clicks on “Add Ingredient” button, the user is redirected to “Extract Ingredient” page and the ingredients are extracted by machine learning APIs, based on the recipe written by the user. This page shows the modal that notifies the machine learning extraction.
       
**15. Extract ingredient page (‘/ingredients/extract’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/ExtractIngredient.png" width="50%"> 
<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/ExtractIngredient_modal.png" width="30%">

+ Show the recipe with automatically extracted food ingredients, food category, and hashtags based on the recipe written in “Create Recipe” page.
+ When the user hovers on “Food category”, “Ingredients” and “Hashtag” sections, the user can see a modal that shows the automatically extracted ones. When the user clicks on that section, the user can see the modal again and edit the contents.
+ The user can change “Food Category”, “Food Ingredient”, “Recipes”, and “Images” on this page, but he/she cannot change ‘Food Name”.
+ If the user clicks on the “Create Recipe” button, then the page links to the “Recipe Detail” page.
+ If the user clicks on the “Back” button, the user can change the food name. Then, the extracted information recommended by the machine learning is lost.
       
**16. Edit Recipe page (‘/recipes/:id/edit’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/EditRecipe.png" width="50%">

+ Edit the recipe.
+ The user can edit the recipe written by own. If the user edits and clicks on “Extract Ingredient” button, the user is redirected to “Extract Ingredient” page. Then, the extracted information recommended by the machine learning is lost.
       
**17. Article List page (‘/articles’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/ArticleList.png" width="50%">

+ Show the articles of the given tab(buy/sell) based on the user's location.
+ This page can be accessed by clicking on "Article List" button in the header.
+ If the user clicks on each article, then the user is redirected to “Article Detail” page.
+ If the user clicks on the "Create Article" button, then the user is redirected to the create article page.
* This page provides “Search” and “Category Filter” Feature. If the user clicks on any of "For Sale", "For Exchange", "For Share" filter, only the articles are shown who matches the selected category. Filters can be deactivated by re-clicking on the corresponding button.
* If the user clicks on the "Buy" or "Sell" tab, only the articles of the given tab are shown.
      
**18. Article detail page (‘/articles/:id’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/ArticleDetail.png" width="50%">

+ Show the article detail.
+ This page can be accessed by clicking on the article on “Article List” page.
+ If the user clicks on "Previous” and "Next" button, the previous/next image of the shown image is shown if it exists.
+ If the user clicks on "Like" button, the article is added to the user's liked list.
+ If the user clicks on "Edit Article" button, the user is redirected to “Edit Article” page.
+ If the user clicks on "Delete Article" button, the article is deleted and the user is redirected to “Article List” page.
+ If the user clicks on "Set Done" button, the article is set done and the user is redirected to “Article List” page.
+ If the user clicks on "Chat" button, the user is redirected to “Chat Detail” page and the chatroom for the article author and the current user open.
      
**19. Create article page (‘/articles/create’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/CreateArticle.png" width="50%">

+ Create a new article.
+ This page can be accessed by clicking on "Create Article" button on “Article List” page.
+  If the user clicks on “Create Article" button, the user is redirected to “Article Detail” page of the newly created article.
+ If the user clicks on "Add Image" button, a modal pops up and the user can upload images.
+ If the user clicks on “Delete Image" button on the added image, the image is removed.
+ If the user clicks on “Item" button, a modal for selecting the item pops up.
       
**20. Edit article page (‘/articles/:id/edit’)**

<img src="https://github.com/swsnu/swpp2020-team7/blob/master/templates/EditArticle.png" width="50%">

+ Edit the article.
+ This page can be accessed by clicking on "Edit Article" button on “Article Detail” page.
+ If the user clicks on “Edit Article" button, the user is redirected to “Article Detail” page of the selected article with the content modified.
      
## Controller
![Controller](https://user-images.githubusercontent.com/59638528/97799090-0bcf1380-1c6f-11eb-8a85-223f6937a669.png)
## Design Details
## 1. Frontend Design
### 1.1. Frontend Relation
![Frontend_Relation](https://user-images.githubusercontent.com/59638528/97799178-c19a6200-1c6f-11eb-8839-359253e3b161.png)
### 1.2. Click Event
![Click_Event](https://user-images.githubusercontent.com/59638528/97799261-41c0c780-1c70-11eb-97e8-3901fee590b4.png)
### 1.3. Frontend Algorithm
### 1.4. Redux Reducers
![Redux_Reducers](https://user-images.githubusercontent.com/59638528/97799205-f1e20080-1c6f-11eb-84ea-8e96e1110ef3.png)
### 1.5. Redux Action Creators
## 2. Backend API

## Implementation Plan
![Implementation_Plan](https://user-images.githubusercontent.com/59638528/97799200-e68ed500-1c6f-11eb-8f5a-caa63c2e3331.png)
## Testing Plan

## Document Revision History
Rev. 1.0 2020/10/17 - initial version