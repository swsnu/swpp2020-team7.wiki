# Project name: 냉파(Naeng Pa)
#### Design and Planning - 2020/10/31, version 1.0

## System Architecture
![System_Architecture](https://user-images.githubusercontent.com/59638528/97799099-20aba700-1c6f-11eb-88d6-9884c9cceed1.png)
## Model
![Model](https://user-images.githubusercontent.com/59638528/97799110-39b45800-1c6f-11eb-86ec-031ec5a5e958.png)
Following image describes a relation schema diagram for Django models of this service. It also shows the methods of each model.
Each of the boxes stands for relation schema. Inside the relation schema, schema attributes are listed with the methods for Django models following. Each arrow designates foreign key constraints. Many-to-many relationship schema are collected on the left side of the image, each of which is connecting two objects in its attributes.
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

The diagram above shows the relation between the views(frontend) and the models(backend). Each of the left-to-right arrows represents http request with user inputs from view, and each of the right-to-arrow shows http response with data from model, with API that the controller uses to transfer data.

## Design Details
## 1. Frontend Design
### 1.1. Frontend Relation
![Frontend_Relation](https://user-images.githubusercontent.com/59638528/97827986-1ccc6300-1d09-11eb-9965-0b4a230e8d05.png)

### 1.2. Click Event
![Click_Event](https://user-images.githubusercontent.com/59638528/97827771-90ba3b80-1d08-11eb-8e5b-060ec7b3f81a.png)

### 1.3. Frontend Algorithm
## **[Components]**

**1. Signup**    

+ onClickLogo() – redirect to Fridge page.
+ onClickSignUp(username: string, name: string, password: string, date-of-birth: string, email: string) – call `POST ‘signup’` api. Make a new user. If id is already exists, alert “this id already exists”. If sign up is successful, redirect to “Regional Setting” page. 


**2. RegionalSetting**

+ onClickLogo() – redirect to “My Fridge” page.
+ onClickRegionSearch(dong-name:string) - search region.
+ onClickRangeSet(range:number) – call `GET 'extract/region'` api. set regional range.
+ onClickRegionConfirm(gu-name:string, dong-name:string, range:number) – call `POST 'users/:id/region'` api. save regional information of user. Redirect to “My Fridge” page.


**3. Login**

+ onClickLogo() – redirect to “My Fridge” page.
+ onClickLogin(username:string, password:string) – call `POST 'login'` api. Login to 냉파. If id or password is wrong, alert `“id or password is wrong”`. If login is successful, redirect to “My Fridge” page.


**4. Mypage**

+ onClickMyInfoTab() – redirect to “My Info” page.
+ onClickMyRecipeTab() – redirect to “My Recipe” page.
+ onClickNotificationTab() – redirect to “My Notification” page.
+ onClickChatRoomListTab() – redirect to “My Chatroom List” page.


**5. UserInfo**

+ onClickUserInfoEdit() – redirect to “Edit My Information” page.
+ onClickPasswordChange() – redirect to “Change Password” page. 

**6. EditUserInfo**

+ onClickConfirmEditUser(name:string, date_of_birth:string, email:string, gu-name:string, dong-name:string, range:number, password:string, profile-image:image) – call `PUT ‘users/:id’` api. Reflect the modified user information to the database. Then redirect to “My Information” page.

**7. ChangePassword**

+ onClickConfirmPassword(password:string) – call `PUT ‘users/:id’` api. Reflect the modified user’s password to the database. Then redirect to “My Information” page. 

**8. UserRecipe**

+ onClickRecipeDetail(id:number) - call `GET 'recipes/:id'` api. redirect to “Recipe Detail” page. 


**9. UserNotification**

+ onClickNotification(id:number) – call `GET 'recipes/:id'` api or `GET 'articles/:id'` api. redirect to the page related to the designated notification. If the related page is deleted, pop up an alert that says `“The page is deleted”`.

**10. ChatRoomList**

+ onClickChatRoom(id:number) – call `GET 'users/:user_id/chatrooms/:id)` api. redirect to “Chat Detail” page, which is the page that shows chatting records with the designated user.


**11. ChatDetail**

+ onClickSendChat(id:number, chat:string) – call `PUT ‘users/:id/chatrooms/:id’` api. Send a new message to the designated user and store it to the database to manage the chatting records. 
+ onClickProfileDetail(id:number) – call `GET ‘users/:id'` api. Show the designated user’s profile.
+ onClickBackToChatRoomList() – redirect to “Chatroom List” page.

 

**12. Fridge**

+ onClickDeleteIngredientFromFridge(id:number) - call `DELETE ‘users/:user_id/fridge/:id’` api. Delete the selected ingredient from the user’s fridge and reflect it to the database.
+ onClickPrevFridge() – If the page cannot show all the ingredients in the user’s fridge in one page, this handler is used to show some elements of the ingredient array of the user’s fridge.
+ onClickNextFridge() – If the page cannot show all the ingredients in the user’s fridge in one page, this handler is used to show some elements of the ingredient array of the user’s fridge.

 

**13. RecipeList** 

+ onClickRecipeDetail(recipe_id: number) – call `GET 'recipes/:id'` api. open “Recipe Detail” page with the given recipe_id. 
+ onClickMostRecentFilter() – sort recipes by registered time.
+ onClickMostPopularFilter() – sort recipes by clicked times.
+ onClickMostRecommendFilter() – sort recipes by number of likes
+ onClickCreateRecipe() – redirect to “Create Recipe” page.
+ onClickSearchRecipe(keyword:string) – show recipes filtered by user input for search.
+ onClickPrevPage() – show the previous 10 pages.
+ onClickNextPage() – show the next 10 pages.
+ onClickPageNumber(page: number) – show more recipes in that page.


**14. RecipeDetail**

+ onClickPrevImage() – show more photos on left side.
+ onClickNextImage() – show more photos on right side.
+ onClickImageDetail() – show the detailed image.
+ onClickRecipeLike(id: number) – call `PUT 'recipes/:id'` api. increments like with given recipe_id.
+ onMouseOverButtons() – show the choices for the author to edit or delete the corresponding recipe.
+ onClickEditRecipe(id: number) – redirect to “Edit Recipe” page with the given recipe_id.
+ onClickDeleteRecipe(id: number) – call `DELETE 'recipes/:id'` api. delete recipe with the given recipe_id.
+ onClickRecipeDetail(id: number) – call `GET 'recipes/:id'` api. redirect to “Article Detail” page with given article_id.
+ onClickCreateComment (id: number, content: string) – call `POST 'recipes/:id/comments'` api. post comment with content.

 

**15. Create/Edit Recipe**

+ onClickAddImage() – add Recipe Image 
+ onClickDeleteImage() – delete Recipe Image
+ onClickBackToRecipeList() – redirect to the Recipe List page. If the user hits the button, an alert pops up that warns that the content could be lost. If the user accepts the confirmation, then the user is redirected to the recipe list page and if the user dismisses the confirmation, then the user stays on the create recipe page. 
+ onClickExtractIngredient (food_name:string, recipe_content:string, cook_time:string, food_image: images) – call `GET 'extract/ingredients'` api, `GET 'extract/foodcategory'` api and `GET 'extract/hashtag'` api for machine learning based recommended food ingredients, food category and hashtags. redirect to the Extract Ingredient page. 


**16. ExtractIngredient**

+ onMouseOverFoodCategory() – if the user mouses over the Food Category button, the modal pops up.
+ onMouseOverIngredient() - if the user mouses over the Ingredient buttons, the modal pops up and the user can update the contents. 
+ onMouserOverHashTag() - if the user mouses over the Hashtag button, the modal pops up and the user can update the contents. 
+ onClickEditFoodCategory() - if the user clicks on the Food Category button, the modal pops up and the user can update the contents. 
+ onClickEditIngredient() - if the user clicks on the Ingredient button, the modal pops up and the user can update the contents. 
+ onClickEditHashtag() - if the user clicks on the Hashtag button, the modal pops up and the user can update the contents. 
+ onClickCreateRecipe(food_name:string, food_category:string, food_images: list of images, cook_time: string, recipe_content:string, ingredients: list of string, hashtags: list of string) – call `POST 'recipes'` api. redirect to the Recipe Detail page. 
+ onClickBackToCreateRecipe() – redirect to the Create Recipe page. If the user hits the button, an alert pops up that asks if the user wants to be redirected to the create recipe page. If the user accepts the confirmation, then the user is redirected to the create recipe page, and if the user dismisses the confirmation, then the user stays on the extract ingredient page.


**17. ArticleList**

+ onClickBuyTab() – show only the articles of the category ‘for buy’.
+ onClickSellTab() – show only the articles of the category ‘for sell’.
+ onClickCreateArticle() – redirect to “Create Article” page.
+ onClickSearchArticle(keyword:string) – show only the articles who has the keyword in her title or content.
+ onClickForSaleFilter()– show only the articles of the category ‘for sale’.
+ onClickForExchangeFilter()– show only the articles of the category ‘for exchange.
+ onClickForShareFilter() – show only the articles of the category ‘for share.
+ onClickLikeFilter() – show only the articles liked by the user .
+ onClickShowMore() – show 12 more articles.


**18. ArticleDetail**

+ onClickPrevImage() – change the current image to the previous one if it exists.
+ onClickNextImage() – change the current image to the next one if it exists
+ onClickChat(user_id:number) – call `POST 'users/:id/chatrooms'` api, if proper chatroom doesn’t exist. call `GET 'users/:id/chatrooms'` api and search the chatroom and redirect to the chatroom page.
+ onClickArticleLike(id:number) – the current article to the user’s liked list and reflect it to database.
+ onClickDone(done: boolean) – call `PUT 'articles/:id'` api and redirect to “Article List” page.
+ onClickEditArticle() – redirect to “Edit Article” page of the current article.
+ onClickDeleteArticle(id:number) – call `DELETE ‘articles/:id’` api and redirect to “Article List” page.
+ onClickProfileDetail(id:number) – call `GET ‘/users/:id'` api. Show the designated user’s profile.

**19. Create/Edit Article**

+ onClickCreateArticle(title:string, item:string, price:string, images:list of images, content:string, sale:string, purpose:string) – call `POST ‘articles’` api(or `PUT ‘articles/:id’` if Edit Article) and redirect to “Article Detail” page of the newly created article.
+ onClickAddImage() – the modal for uploading new image pops up.
+ onClickDeleteImage() – selected image removed from the state.
+ onClickForBuy() – set state ‘isForBuy’ true, ‘isForSell’ false.
+ onClickForSell() – set state ‘isForSell’ true, ‘isForBuy’ false.
+ onClickForSale() – set state ‘isForSale’ true.
+ onClickForExchange() - set state ‘isForExchange’ true.
+ onClickForShare() - set state ‘isForShare’ true.

**20. AddIngredient**

+ onClickAddIngredientToFridge(ingredient:string, category:string) – call `POST ‘users/:user_id/fridge’` api. Add ingredients to the user’s fridge and reflect it to the database.
+ onClickDeleteIngredient() – delete search keyword of ingredient.
+ onClickSearchIngredient(ingredient:string) – search for specific ingredient the user typed in.

**[Subcomponents]**

**1. Comment**

+ onClickCreateRecomment(recipe_id: number, id: number, content: string) – call `POST 'recipes/:recipe_id/comments/:id/create'` api. create comment with given recipe id.
+ onClickEditComment() – show textarea so that the user can edit comment.
+ onConfirmEditComment(recipe_id: number, comment_id: number, comment:string) - call `PUT 'recipes/:recipe_id/comments/:id'` api. edit comment with given content.
+ onClickDeleteComment(recipe_id: number, id: number) – call `DELETE 'recipes/:recipe_id/comments/:id'` api. the user can delete comment.
+ onClickCommentLike(recipe_id: number, id: number) – call `PUT 'recipes/:recipe_id/comments/:id'` api. toggle “Like” with given the comment_id.
+ onClickCommentDisLike(recipe_id: number, id: number) – call `PUT 'recipes/:recipe_id/comments/:id'` toggle “Dislike” with given the comment_id. 


**2. Hashtag**

+ onClickHashtag(hashtags:list of string) – the user can edit hashtag.


**3. Navigation**

+ onClickLogo() – navigate to “My Fridge” page.
+ onClickNotificationTab() – navigate to “Notification” page.
+ onClickMyPageTab() – navigate to “My Page” page.
+ onClickLogoutTab() – call `POST 'logout'` api. logout.


**4. Header**

+ onClickFridgeTab() – navigate to “My Fridge” page.
+ onClickRecipeTab() – navigate to “Recipe List” page.
+ onClickBoardTab() – navigate to “Article List” page.


**5. TodayIngredient**

+ onClickDeleteTodayIngredient(id:number) - call `PUT 'users/:user_id/fridge/:id'` api. delete the selected ingredient from the user’s Today’s Ingredient. 
+ onClickAddTodayIngredient(id:number) – call `PUT 'users/:user_id/fridge/:id'` api. add the selected ingredient to the user’s Today’s Ingredient.

**6. TodayRecipe**

+ onClickRecipeDetail(id:number) – call `GET 'recipes/:id'` api. redirect to “Recipe Detail” page of the selected recipe. 

**7. TodayStar**

+ onClickProfileDetail(id:number) – call `GET ‘/users/:id'` api. Show the designated user’s profile.

**8. Article**

+ onClickArticleDetail(id:number) – call `GET 'articles/:id'` api. redirect to “Article Detail” page of the selected article.
### 1.4. Redux Reducers
![Redux_Reducers](https://user-images.githubusercontent.com/59638528/97799205-f1e20080-1c6f-11eb-84ea-8e96e1110ef3.png)

### 1.5. Redux Action Creators
**1. User Action**    

**[state]**    
- logged_user : user object(`{id:int, username:string, name:string, password:string, date_of_birth:string, email:string, profile_image:image, gu-name:string, dong-name:string, range:int, naengpa_score:int}`)
- selected_user: user object(the designated user’s profile) 
- today_star: list of user object
- notification: list of notification object of logged user    

**[action]**
- signup(username: string, name: string, password: string, date-of-birth: string, email: string)
   - `POST(‘/api/signup/’)` 
   - create new user with username, name, password, email, date of birth
- setRegion(gu-name:string, dong-name:string, range:number) 
   - `POST(‘/api/users/:id/region)`
   - set region info of user with ‘gu-name’, ‘dong-name’ and ‘range’ info 
- login(username:string, passoword:string) 
   - `POST(‘/api/login/’)` 
   - login with given username and password 
- logout() 
   - `POST(‘/api/logout/’)` 
   - logout
- getUserProfile(id:number) 
   - `GET(‘/api/users/:id’)` 
   - get specific user info 
- editUser(name:string, date-of-birth:string, email:string, gu-name:string, dong-name:string, range: number, password:string, profile-image:image) 
   - `PUT(‘/api/users/:id/’)`  
   - edit user information with ‘name’, ‘date of birth’, ‘email’, ‘gu-name’, ‘dong-name’, ‘range’, ‘profile-image’ and ‘password’. 
- changePassword(password: password) 
   - `PUT(‘/api/users/:id/’)`
   - change user’s password
- getNotifications(id:number) 
   - `GET(‘/api/users/:id/notification’)`
   - get user notifications

**2. Chatroom Action**   

**[state]**
- chatroom_list: list of chatroom object (`{id:int, chat_member:int, chat:[{content:string, author:id}, {...}, ...], recipe_id:int}`)
- chat_detail: chatroom object 

**[action]**
- getChatRoomList() 
   - `GET (‘/api/users/:id/chatrooms/’)`  
   - get all the chatroom list from the backend data.
- getChatRoom(id:number) 
   - `GET(‘/api/users/:user_id/chatrooms/:id/’)` 
   - get specific chatroom info 
- createChatRoom(id: number) 
   - `POST(‘/api/users/:id/chatrooms/)`  
   - create new chatroom with specific user id argument.
- sendChat(id:number, chat: string) 
   - `PUT (‘/api/users/:user_id/chatrooms/:id)` 
   - edit specific chatroom with the given chat information

**3. Fridge Action**     

**[state]** 
- ingredient_list: list of ingredient object(`{id:int, ingredient:string, category:string}`) 
- user_ingredients: list of ingredients in user’s fridge
- searched_ingredients: list of ingredients(the result of search ingredient action)

**[action]**
- getFridge(id:number) 
   - `GET(‘/api/users/:id/fridge/’)` 
   - get Fridge Information of logged user  
- addIngredientToFridge (ingredient:string, category:string) 
   - `POST(‘/api/users/:id/fridge/’)` 
   - add new ingredient with food category to logged user’s fridge
- deleteIngredientFromFridge (id: number) 
   - `DELETE(‘/api/users/:user_id/fridge/:id’)` 
   - delete specific ingredient from logged user’s fridge 
- searchIngredient(ingredient: string) 
   - search for specific ingredient the user typed in and return the target ingredient
- toggleTadayIngredient(id: number) 
   - `PUT(‘/api/users/:user_id/fridge/:id’)`
   - toggle today’s Ingredient attribute of ingredient. This action is called when the user clicks on addTodayIngredient button or deleteTodayIngredient button. 

**4. Recipe Action**   

**[state]**
- today_recipe: list of recipe object (`{id:int, food_name:string, food category:string, food_images:[image, image,...], cook_time:string, recipe_content:string, ingredients:[{ingredient:string, quantity:string}, {...}, ...], hashtags: [hashtag:string, ...]}`)
- recipe_list: list of recipe object
- my_recipes: list of recipe object
- selected_recipe: recipe object
- searched_recipes: list of recipe object 

**[action]**
- getRecipeList() 
   - `GET (‘/api/recipes/’)`
   - get all the recipe list from the backend data.
- getRecipe(id:number)  
   - `GET(‘/api/recipes/:id/’)`  
   - get specific recipe info and save it to the ‘selected_recipe’ state.
- searchRecipe(keyword:string) 
   - get filtered recipe list which contains the contents the user typed in.
- createRecipe(food_name:string, food_category:string, food_images: list of images, cook_time: string, recipe_content:string, ingredients: list of string, hashtags: list of string) 
   - `POST(‘/api/recipes/’)`  
   - create new recipe with food name, food category, food images, cook time, recipe content, necessary ingredients, and hashtags.
- editRecipe(food_name:string, food_category:string, food_images: list of images, cook_time: string, recipe_content:string, ingredients: list of string, hashtags: list of string)
   - `PUT (‘/api/recipes/:id/’)` 
   - edit specific recipe with the given recipe information.
- deleteRecipe(id:number) 
   - `DELETE(‘/api/recipes/:id/’)`
   - delete specific recipe.
- likeRecipe(id:number) 
   - `PUT(‘/api/recipes/:id/like’)`
   - toggle like count for like and dislike the recipe

**5. Ingredient Action**   

**[state]** 
- todays_ingredient: list of ingredient object(`{id:int, name:string, category:string, quantity:string}`)
- ingredient_list: list of ingredient object

**[action]**
- getIngredientList() 
   - `GET (‘/api/Ingredients/’)`  
   - get all the ingredients from the backend data.

**6. Comment Action**   

**[state]** 
- comments: list of comment object(`{id: int, content:string, like_count:int, dislike_count:int, recomments:[{recomment_id: int, content: string, …}, {…}]}`)    

**[action]**
- getCommentList(recipe: string) 
   - `GET (‘/api/recipes/:id/comments/’)`  
   - get all the comment list from the backend data 
- createComment(id:number, content: string) 
   - `POST(‘/api/recipes/:id/comments/’)` 
   - create new comment with content input
- deleteComment(recipe_id:number, id:number) 
   - `DELETE(‘/api/recipes/:recipe_id/comments/: id/’)`
   - delete specific Comment.
- editComment(recipe_id: number, id: number, comment:string,) 
   - `PUT(‘/api/recipes/:recipe_id/comments/: id/’)`
   - edit specific comment with the given comment information
- likeComment(recipe_id:number, id:number) 
   - `PUT(‘/api/recipes/:recipe_id/comments/:id/’)`
   - like comment 
- dislikeComment(recipe_id:number,, id:number) 
   - `PUT(‘/api/recipes/:recipe_id/comments/:id/’)`
   - dislike comment 

**7. Article Action**    

**[state]** 
- article_list: list of article object(`{id:int, title:string, item:string, images:[image, …], content:string, price:string, sale-filter:string, purpose-filter:string, region:string, done:boolean}`) 

**[action]**
- getArticleList() 
   - `GET (‘/api/articles/’)`  
get all the article list from the backend data.(show only when ‘is_done’ attribute is false).
- getArticle(id:number)  
   - `GET(‘/api/articles/:id/’)` 
   - get specific article info 
- searchRecipe(keyword:string) 
get filtered recipe list which contains the contents the user typed in.
- createArticle(title:string, item:string, price:string images:list of images, content:string, sale:string, purpose:string) 
   - `POST(‘/api/articles/’)` 
   - create a new article
- deleteArticle(id:number) 
   - `DELETE(‘/api/articles/:id/’)`
   - delete specific article.
- editArticle(title:string, item:string, price:string images:list of images, content:string, sale:string, purpose:string, done:boolean)
   - `PUT (‘/api/articles/:id/’)` 
   - edit specific article with the given Article information
- likeArticle(id:number) 
   - `PUT(‘/api/articles/:id/like’)`
   - toggle like count for like and dislike the article

**8. Machine Learning Action**   

**[state]**
- ingredients: list of ingredient object(`{id:int, name:string, category:string}`)    
- food_category: string    
- hashtags: list of hashtag object
- region : `{id:int, gu-name:string, dong-name:string, range:int}`      

**[action]**
- getIngredients(recipe_content: string)
   - `GET(‘/api/extract/ingredient’)`
   - recommend ingredients for the recipe using KoNLPy, POS
- getFoodCategory(food_name:string, food_image: images)
   - `GET(‘/api/extract/foodcategory’)`
   - recommend food category for the recipe using machine learning api(food-types-detection, food-group-detection: www.logmeal.es)
- getHashTag(food_name:string, food_image:images, recipe_content:string)
   - `GET(‘/api/extract/hashtag’)`
   - recommend hashtag for the recipe using machine learning api 
- getRegion(range:number) 
   - `GET('/api/extract/region')`
   - get region information(gu, dong) by kakako map api

## 2. Backend API
Following chart shows the RESTful APIs specifications. We used the models we discussed in the MVC architecture section.

| **Model**      | **API**                                   | **GET**                     | **POST**                | **PUT**                   | **DELETE**                  |
| -------------- | ----------------------------------------- | --------------------------- | ----------------------- | ------------------------- | --------------------------- |
| **User**       | */signup*                                 |                             | create new user         |                           |                             |
|                | */login*                                  |                             | login & get  auth token |                           |                             |
|                | */logout*                                 |                             | logout                  |                           |                             |
|                | */users/:id*                              | get specific user           |                         | edit user info            |                             |
|                | */users/:id/region*                       |                             | set region              |                           |                             |
|                | */users/:id/fridge*                       | get specific  user’s fridge | add ingredient          |                           |                             |
|                | */users/:user_id/ingredient/:id*          |                             |                         | edit ingredient           | delete ingredient           |
|                | */users/:id/notification*                 | get user  notifications     |                         |                           |                             |
| **Chatroom**   | */users/:id/chatrooms*                    | get chatroom list           | create new  chatroom    |                           |                             |
|                | */users/:user_id/chatrooms/:id*           | get specific  chatroom      |                         | edit chatroom info        
| **Recipe**     | */recipes*                                | get recipe list             | create new recipe       |                           |                             |
|                | */recipes/:id*                            | get specific  recipe        |                         | edit recipe info          | delete specific  recipe     |
|                | */recipes/:id/like*                       |                             |                         | toggle recipe like     |                             |
| **Ingredient** | */recipes/:id/ingredients*                | get ingredient  list        |                         |                           |                             |
| **Comment**    | */recipes/:id/comments*                   | get comment list            | create new comment      |                           |                             |
|                | */recipes/:recipe_id/comments/:id*        |                             |                         | edit comment info         | delete specific  comment    |
|                | */recipes/:recipe_id/comments/:id/like*   |                             |                         | toggle comment like         |                             |
|                | */recipes/:recipe_id/comments/:id/dislike*|                             |                         | toggle comment dislike         |                             |
| **Article**    | */articles*                               | get article list            | create new article      |                           |                             |
|                | */articles/:id*                           | get specific  article       |                         | edit article info         | delete specific  article    |
|                | */articles/:id/like*                      |                             |                         | toggle article like  count |                             |
| **ML**         | */extract/ingredients*                    | get ingredient list         |                         |                           |                             |
|                | */extract/foodcategory*                   | get food category           |                         |                           |                             |
|                | */extract/hashtag*                        | get hashtag list            |                         |                           |                             |
|                | */extract/region*                         | get region                  |                         |                           |                             |


## Implementation Plan
We will develop ‘Sign up’, ‘Login’, ‘My Fridge’, ‘Create Recipe’, ‘Create Article’, ‘Recipe List’, ‘Recipe Detail’ and ’Article List’ page until sprint 3 so that we can construct the user related backend initially. Then we will develop other pages in order considering their dependencies.

![Implementation_Plan](https://user-images.githubusercontent.com/59638528/97799200-e68ed500-1c6f-11eb-8f5a-caa63c2e3331.png)

The division of work is determined based on the difficulties of tasks and the estimates of the time for tasks. First, the difficulties of tasks are expressed as numbers between 1 and 5. Second, the estimates of the time for tasks are in minutes.

| **Page**                      | **Feature**                              | **Difficulties** **(1-5)** | **Time**  **(days)** | **Sprints** | **Person** | **Challenge**                              |
| ----------------------------- | ---------------------------------------- | -------------------------- | -------------------- | ----------- | ---------- | ------------------------------------------ |
| **Sign up**                   | Sign up  and go to regional setting page | 1                          | 1                    | 3           | Sunyoung           |                                            |
| **Login**                     | Login and go to Main page                | 1                          | 1                    | 3           | Sunyoung           |                                            |
| **Logout**                    | Logout and go to Login page              | 1                          | 1                    | 3           | Sunyoung           |                                            |
| **My Fridge**                 | Manage  my fridge                        | 4                          | 4                    | 3           | Jane, Eunsung           | Constructing  Food data DB                 |
| **Create  Recipe**            | Create & Edit Recipe                     | 4                          | 4                    | 3           | Eunjoo           |                                            |
| **Extract  Ingredient**       | Implement  ML function                   | 5                          | 5                    | 3           |            | Implementing  Text Extraction ML Functions |
| **Create  Article**           | Create article                           | 2                          | 2                    | 3           |            |                                            |
| **Recipe List**               | Show  recipes                            | 2                          | 2                    | 4           |            |                                            |
| **Recipe Detail**             | Show recipe detail                       | 3                          | 3                    | 4           |            |                                            |
| **Article List**              | Show  articles                           | 2                          | 2                    | 4           |            |                                            |
| **Extract  Ingredient cont.** | ML continue                              | 5                          | 5                    | 4           |            | Analyzing image data to categorize food    |
| **Edit  Article**             | Edit  article                            | 2                          | 2                    | 4           |            |                                            |
| **Article  Detail**           | Show article detail                      | 2                          | 2                    | 4           |            |                                            |
| **Regional  setting**         | Set  region of user                      | 3                          | 3                    | 4           |            | Using  map API                             |
| **Comment**                   | Comment                                  | 3                          | 3                    | 5           |            |                                            |
| **My page**                   | Show  users info                         | 1                          | 1                    | 5           |            |                                            |
| **My Page**                   | chatting                                 | 3                          | 3                    | 5           |            |                                            |
| **My Page**                   | Show  users recipe                       | 1                          | 1                    | 5           |            |                                            |
| **My Page**                   | notification                             | 3                          | 3                    | 5           |            |                                            |

## Testing Plan
**1. Unit Testing**

Every components, classes, and functions would be tested using the following frameworks. Our aim is to maintain the coverage over 90%.

+ React: Jest & Enzyme

+ Django: Python unit test

**2. Functional Testing**

Every APIs would be tested using the following frameworks. We will develop the test codes according to our API development schedule.

+ React: Jest & Enzyme

+ Django: Python unit test

**3. Acceptance & Integration Testing**

We plan to test our user stories with Travis CI.
## Document Revision History
Rev. 1.0 2020/10/31 - initial version        
Rev. 1.1 2020/11/2 - edited action/reducer & backend API & frontend algorithm & template images