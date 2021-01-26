**Team 7 Final Report**

## Naengpa

**`Eunjoo Jung, Jane Shin, SunYoung Hwang, Eunsung Lim`**

### **1. Abstract**
Naengpa provides a fridge management solution for people who live alone. Recipes are recommended based on the ingredients registered by the user. Also, Naengpa suggests contacting with the neighbors so that the users can buy, exchange, or share food ingredients.
***

### **2. Motivation**

People who live alone tend to order delivery foods even though the ingredients in the fridge are going bad. To solve this problem, “Cleaning out my fridge(냉장고 파먹기)” content was popular on YouTube, which is to save money and expand the space in the fridge by making quite delicious foods using the remaining ingredients.

Based on this content, we are going to start a service named ‘Naengpa’. Until now it has been difficult for an individual to “clean out” the fridge because he or she doesn’t know what ingredients are in the fridge and what food to cook. Naengpa would solve it by recommending recipes based on the materials registered by the user. Also, people who live alone often throw away more than half of the ingredients due to the large amount of ingredients they purchased. So, Naengpa suggests contacting their neighbors and buy or exchange food ingredients!

***

### **3. Competitive Landscape**

Compared to existing services, Naengpa has distinct target customers, which are single-person households and students who live alone. Also, we are applying machine learning to various features so that users can have more convenient/satisfactory experience when using our service. There are many simple recipe recommendation sites, but Naengpa is unique in that we added the ingredient transaction feature along with recipe recommendations.

***

### **4. Design**

**4.1. System Architecture**
![4-1](https://user-images.githubusercontent.com/52408635/105838093-fc175f00-6012-11eb-8791-20828a5e4a38.png)

**4.1.1. Model**

Following image describes a relation schema diagram for Django models of this service. It also shows the methods of each model. Each of the boxes stands for relation schema. Inside the relation schema, schema attributes are listed with the methods for Django models following. Each arrow designates foreign key constraints. Many-to-many relationship schema are collected on the left side of the image, each of which is connecting two objects in its attributes.

![4 1 1](https://user-images.githubusercontent.com/52408635/105838110-ffaae600-6012-11eb-9577-8874d627902d.png)

**4.1.2. View**

Brief view relationship is as follows:

![4 1 2](https://user-images.githubusercontent.com/52408635/105838154-0df90200-6013-11eb-9d09-280fb728ed67.png)

For detailed explanations about each page, please refer to Design and Planning Document.

**4.1.3. Controller**

![4 1 3](https://user-images.githubusercontent.com/52408635/105839001-37665d80-6014-11eb-9606-6c147c4e2857.png)

The diagram above shows the relation between the views(frontend) and the models(backend). Each of the left-to-right arrows represents http request with user inputs from view, and each of the right-to-arrow shows http response with data from model, with API that the controller uses to transfer data.

**4.2. Frontend & Backend Design**

**4.2.1. Frontend**

![4 2 1](https://user-images.githubusercontent.com/52408635/105839006-39c8b780-6014-11eb-80c3-54699cbe939a.png)

**4.2.2. Backend**

Following chart shows the RESTful APIs specifications. We used the models we discussed in the MVC architecture section.
| **Model**      | **API**                                   | **GET**                     | **POST**                | **PUT**                   | **DELETE**                  |
| -------------- | ----------------------------------------- | --------------------------- | ----------------------- | ------------------------- | --------------------------- |
| **User**       | */signup*                                 |                             | create new user         |                           |                             |
|                | */login*                                  |                             | login & get  auth token | check duplicates                          |                             |
|                | */logout*                                 |  logout                     |                         |                           |                             |
|                | */users*                              | get user list           |                         |             |                             |
|                | */users/:id*                              | get specific user           |                         | edit user info            |                             |
|                | */users/:id/password*                       |                             |              | change password                          |                             |
|                | */users/:id/fridge*                       | get specific  user’s fridge | add new ingredient          |                           |                             |
|                | */users/:user_id/ingredient/:id*          |                             |                         | toggle ingredient           | delete ingredient           |
|                | */users/:id/recipes*          |    get user's recipe list                         |                         |            |            |
|                | */users/:id/articles*                 | get user's article list    |                         |                           |                             |
|                | */notifications/:id*                 |      |                         |                           |    delete notification                         |
|                | */regions*                 | get region info     |                         |                           |                             |
| **Chatroom**   | */chatrooms*                    | get chatroom list           | create new  chatroom    |                           |                             |
|                | */chatrooms/:id*           | get specific  chatroom      |                         |  send message        |delete specific chatroom
| **Recipe**     | */recipes*                                | get recipe list             | create new recipe       |                           |                             |
|                | */recipes/:id*                            | get specific  recipe        |                         |           | delete specific recipe     |
|                | */recipes/:id/like*                       |                             |                         | toggle recipe like     |                             |
|                | */recipes/today*                       |    get today recipe list                         |                         |     |                             |
| **Ingredient** | */ingredients*                | get ingredient  list        |                         |                           |                             |
| **Comment**    | */comments*                   |             | create new comment      |                           |                             |
|     | */comments/:id*                   |             |     |        edit comment info                   |   delete specific comment                          |
|     | */comments/:id/like*                   |             |           |      toggle comment like                     |                             |
| **Article**    | */articles*                               | get article list            | create new article      |                           |                             |
|                | */articles/:id*                           | get specific  article       |                         | edit article info         | delete specific  article    |
| **Food Category**    | */foodcategory*                   | get food category list            |      |                           |                             |


***

### **5. Implementation Details**

**5.1. Brief Development Process**

**5.1.1. Typescript**

Naengpa consists of 20 Django models, 40 API points, 40 redux actions, and 43 components, which is a considerable size of service compared to other teams. For robust and efficient development, we decided to use Typescript. Our overall frontend codes are written in well-maintained in Typescript, and each of the components are managed in a way that data can transfer without any error by constructing a robust interface model.

**5.1.2. Git**

For software configuration management, we exploited Git. In detail, 1170+ commits and 110+ PRs are reflected.

**5.1.3. Structured Programming**

We structured our backend as 7 apps and separated utils into individual apps. We also separated settings and wsgi files, dividing into debugging and deployment version. Our frontend is well-organized into actions, reducers, components, containers, interface models, and utils.

**5.1.4. Lint**

We overrided based on airbnb rules so that we can co-work in a uniform format.

**5.1.5. Automation using shell script**

We have automatically done library installation, migration, server operation and other process using a single shell script. We optimized our procedure of lint, test, and deployment by utilizing shell scripts.

**5.2. Databases, Libraries, Frameworks, and External Services**

**5.2.1. Backend**

- Redis: in-memory data structure store for caching
- django-redis: Redis cache backend for Django
- psycopg2: PostgreSQL adapter for python
- konlpy: Python package for natural language processing (NLP) of the Korean language → used Kkma morpheme analyzer tool
- boto3: AWS SDK for python
- djangorestframework-gis: Geographic add-ons for Django Rest Framework
- uWSGI: Python’s hosting service standard WSGI’s full stack implementation for building hosting services → used to connect django with nginx
- Pillow: function factory for processing image
- pylint: static code analysis tool for python

**5.2.2. Frontend**

- TypeScript: programming language with strict syntactical superset of JavaScript and optional static typing
- material-ui: React UI Framework
- axios: Promise based HTTP client to fetch backend APIs
- dotenv: used to manage credentials
- jest, enzyme: testing tools for react
- redux: tools for managing application state
- (Built-in) React/Redux hooks: React/Redux addition for managing state and store at ease
- react-toastify: tools for adding notifications with ease
- react-infinite-scroll-component: tools for implementing infinite scroll at ease
- eslint: static code analysis tool for typescript(javascript)

**5.2.3. DevOps**

- Nginx: web server, also connected to Django by uWSGI
- EC2: provides Virtual computing environments
- RDS: RDB in cloud
- S3: storage to store photos
- Travis CI: hosted continuous integration service used to build and test pushes/PRs
- SonarCloud: static code analyzer for continuous code quality
- Git: distributed version control system
- Github: repository and issue tracking service for collaboration

**5.3. Deployment**

**5.3.1. AWS, DNS setup**

AWS EC2 : Security group TCP 22, 80, 443 port open all, elastic ip issuance and connection AWS RDS: allow public access, open security group TCP 5432 port to ec2 ip only DNS: Register ec2 elastic ip to address perchased in gabia. Register ssl certificate DNS TXT record as _acme-challenge host. Register @ host.

**5.3.2. EC2 setup**

- python, virtualenv, pip

![5 3 2-1](https://user-images.githubusercontent.com/52408635/105839009-3b927b00-6014-11eb-89fc-37e89ae29ab6.png)
- npm, node, yarn

![5 3 2-2](https://user-images.githubusercontent.com/52408635/105839016-3d5c3e80-6014-11eb-9830-51187452b4b3.png)
- redis

![5 3 2-3](https://user-images.githubusercontent.com/52408635/105839019-3f260200-6014-11eb-87d3-0f2e3d669ec5.png)
- gdal for postgis, java for konlpy

![5 3 2-5](https://user-images.githubusercontent.com/52408635/105839033-42b98900-6014-11eb-9db8-9967d10114da.png)
- postgresql

![5 3 2 6](https://user-images.githubusercontent.com/52408635/105839036-43eab600-6014-11eb-870e-fd0749d94675.png)
- application

![5 3 2 7](https://user-images.githubusercontent.com/52408635/105839049-46e5a680-6014-11eb-8558-1199449164b8.png)
- frontend build

![5 3 2 8](https://user-images.githubusercontent.com/52408635/105839073-4cdb8780-6014-11eb-85d5-363d0b4b96af.png)
- ssl

![4-ssl](https://user-images.githubusercontent.com/52408635/105842050-fb81c700-6018-11eb-8007-74072588136f.png)
- nginx

![4-nginx](https://user-images.githubusercontent.com/52408635/105842134-0e949700-6019-11eb-92ac-7e43e8e73681.png)
![4-nginx2](https://user-images.githubusercontent.com/52408635/105842149-13f1e180-6019-11eb-8884-400b5f024163.png)
- uwsgi

![5-ni](https://user-images.githubusercontent.com/52408635/105842090-08061f80-6019-11eb-8922-4ea642b8856b.png)
![5-ni2](https://user-images.githubusercontent.com/52408635/105842099-09cfe300-6019-11eb-98a5-1677982d8872.png)
- deploy.sh

![5-deploy](https://user-images.githubusercontent.com/52408635/105842157-18b69580-6019-11eb-8a78-225295e0e899.png)

**5.3.3. travis CI automatic deployment setting**

[https://dev.to/gortron/deploying-to-aws-with-travis-via-ssh-315a](https://dev.to/gortron/deploying-to-aws-with-travis-via-ssh-315a) When applying the above article, in ssh key setting part, We should get a github token to login travis, pass a ssh key after changing setting values of login part in ec2 and change properly a path.

**5.4. Performance**

When trying GET/api/users/ 100 times from localhost using load test, it took 35 seconds as follow:

![5 4-1](https://user-images.githubusercontent.com/52408635/105839084-4fd67800-6014-11eb-9306-cc0885f619df.png)

The respond was at a very slow rate when under load, even though there are no more than 10 user data.

When redis caching is applied, 100 load tests in the same environment are passed in 0.2 seconds, as follows:

![5 4 2](https://user-images.githubusercontent.com/52408635/105839103-5533c280-6014-11eb-94ed-8519a84c3fa8.png)

10k load tests in the same environment are passed in 20 seconds. So we introduced redis caching overall to improve load testing performance.

***

### **6. Lessons Learned**
- Structuration: We needed an efficient structure due to the large scale of our service. In backend, we structuralized by separating 7 apps and util app. In frontend, we managed actions, reducers, components, containers, interface models and utils by structuralizing in a good manner. By structuralizing, management of code was easy and few conflicts occurred when merging.
- Speed improvement: According to Google, in the retail industry, the conversion rate could drop by up to 20 percent for every one second delay in page loading. Therefore, speed improvement was a very important task, so we introduced redis caching in overall part for speed improvement. Also we improved performance by optimizing database access in Django ORM and by processing most of task in DB query level.
- UI, UX: In order to make user interface convenient, we designed template using xd for user-friendly service and actively used scss. We used precise notifications, inter-user chats, and detailed toast notifications to discuss how to enhance the user experience.

***

### **7. Conclusion**

Naengpa is a fridge management and ingredient trade service as main features. Our frontend design consists of 20 API points, 40 redux actions, 43 components. The backend design consists of 20 django models and view. For implementation, we used React and Django, Django-redis, psycopg2, konlpy, djangorestframework-git, Pillow, material-ui, jest, enzyme, react-toastify, EC2, Nginx, and other tools to keep our code clean and consistent. By following the overall course and project, we could obtain useful techniques and concepts for software development. Also, we realized the importance of data management and speed improvement using redis caching. Thanks to efforts to efficient data processing and improve speed, Naengpa has become a more efficient and convenient service. In addition, we improved completeness by constructing user-friendly UI and UX.

***

### **8. Appendix**

**8.1. Progress**

**8.1.1. Speed Improvement**

- We optimized our service exploiting features of Django ORM so that most of the operations can be done in DB query level. We exploited features such as db_index, annotate, F, Q, exclude, and select/prefetch_related to efficiently get required data as Django query.
- To minimize loading time, we use a technique that preloads all the pre-loadable data. Ingredient list, Today Star and Today Recipe information are preloaded when the user signs in, and region list is preloaded when the user signs up.
- We designed to utilize the loaded data. If valid data is already in the redux store, we did not import data unnecessarily. We utilized local storage to store login information, and session storage to reduce data loading.
- In case of recipes, results should appear quickly with the appropriate sort after search, page, category settings, and latest/popular/recommended filters applied. In case of postings, results should appear quickly after search, pages, barter/exchange/share, and region filters applied. At the DB query level, filters and sorting were applied, and procedure of importing actual data was optimized by individual caching. For example, infinite scrolling technique is applied to article list page, and the page loading is very fast that it seems to bring data as a whole.

**8.1.2. Data Management**

We acknowledged that our service requires data of good quality. Therefore, we put in effort to collect such data automatically.

- Ingredient category data: We managed selected data list in a file and filled in data by inputting as an automatic command.
- Recipe data: We manually inputted contents and image files of recipes and saves as an excel file. We extracted ingredients in an automated command. We handled image uploading and Naengpa score in order.
- Article data: We collected data by web crawling and inputted them using an automatic command/
- User data: We randomly created users brought from faker. We also randomly inputted profile images to users.
- Region data: We inputted data collected by crawling a government site by an automated command, and automatically calculated a list of regions within certain range(1, 2, 3, 4(km)) then stored them in a separate many -to-many table.
- Like data: We randomly generated massive amount of like data.

**8.1.3. Robustness**

- URL redirection: Even though our service is quite a large scale, Naengpa is very robust considering handling several exceptional user behaviors. When accessing multiple pages directly with URL, both stored data and user validation are performed to prevent proper data from being imported, displayed or changed.
- Error handling: Both backend and front end have solid error handling by type. Transactions are also applied to all. The screen shown when there is no data, such as notification, or user notification for each error type is well made so that users rarely get embarrassed.
- Caching: The entire area of the service is cached. There are many models that are related to each other, so it was difficult to maintain the validity of caching. For example, recipe details are related to 7 models, including author, recipe, recipe image, comment, comment, comment like, and related article. We properly designed to update cached data according to changes in these models.
- Loading: We implemented a skeleton loading window that looks exactly like the actual content to be displayed in the pages. This feature enables users to user the service in a highly intuitive and continuous manner.

**8.2. Challenges**

**8.2.1.** Due to the structure of our service, there was a challenge that the amount of data to be delivered to the user was quite massive. We tried to deal with this challenge by actively applying Redis caching, to significantly improve load testing performance. However, the results of the load test were still not very good in the recipe, article list, etc. and we thought that these problems were related to image data and search/filtering features. Therefore,  we designed recipe and article data to be cached separately to ensure maximum utilization of caching. Only id of search, filtered and corresponding page of recipes/articles were obtained at the db query level, all of which are retrieved from individual cached data. As a result, we achieved very good load testing performance and loading speed using these techniques.

**8.2.2.** Despite caching, the load test results were somewhat unsatisfactory due to image data. Thus, we compressed, resized images at frontend, and sent them to the backend for storage when uploading photos.

**8.2.3.** Since we applied regional filtering feature to articles, only articles written by users residing in areas within certain range(1-4km) set by the user should be imported. PostGIS was applied to Postgresql DB for distance calculation, sorting, and filtering at DB level, but the calculation was still complex and massive. Based on the fixed regional list and range options, we created a many-to-many table that stores a list of regions and different regions for each region and for each range to organize the logic that allows region-based post filtering by simply getting and filtering id lists from that table.

**8.3. Test Coverage Report**

**8.3.1. Frontend**

<img width="507" alt="Screen Shot 2021-01-26 at 9 05 10 PM" src="https://user-images.githubusercontent.com/52408635/105843015-6aabeb00-601a-11eb-93aa-d5dad6ef35d4.png">
<img width="505" alt="Screen Shot 2021-01-26 at 9 06 07 PM" src="https://user-images.githubusercontent.com/52408635/105843022-6c75ae80-601a-11eb-83f5-1e37ca5b4125.png">

**8.3.2. Backend**

<img width="289" alt="Screen Shot 2021-01-26 at 9 06 27 PM" src="https://user-images.githubusercontent.com/52408635/105843035-70a1cc00-601a-11eb-85e0-9a539d576ebc.png">
<img width="285" alt="Screen Shot 2021-01-26 at 9 06 35 PM" src="https://user-images.githubusercontent.com/52408635/105843045-739cbc80-601a-11eb-9943-a080ee81070d.png">