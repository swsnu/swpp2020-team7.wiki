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

**4.1.1. Model**

Following image describes a relation schema diagram for Django models of this service. It also shows the methods of each model. Each of the boxes stands for relation schema. Inside the relation schema, schema attributes are listed with the methods for Django models following. Each arrow designates foreign key constraints. Many-to-many relationship schema are collected on the left side of the image, each of which is connecting two objects in its attributes.

**4.1.2. View**

Brief view relationship is as follows:

For detailed explanations about each page, please refer to Design and Planning Document.

**4.1.3. Controller**

The diagram above shows the relation between the views(frontend) and the models(backend). Each of the left-to-right arrows represents http request with user inputs from view, and each of the right-to-arrow shows http response with data from model, with API that the controller uses to transfer data.

**4.2. Frontend & Backend Design**

**4.2.1. Frontend**

**4.2.2. Backend**

Following chart shows the RESTful APIs specifications. We used the models we discussed in the MVC architecture section.

[제목 없음](https://www.notion.so/0193955699774c93a21d382aa5bd1aee)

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
- npm, node, yarn
- redis
- gdal for postgis, java for konlpy
- postgresql
- application
- frontend build
- ssl
- nginx
- uwsgi
- deploy.sh

**5.3.3. travis CI automatic deployment setting**

[https://dev.to/gortron/deploying-to-aws-with-travis-via-ssh-315a](https://dev.to/gortron/deploying-to-aws-with-travis-via-ssh-315a) When applying the above article, in ssh key setting part, We should get a github token to login travis, pass a ssh key after changing setting values of login part in ec2 and change properly a path.

**5.4. Performance**

When trying GET/api/users/ 100 times from localhost using load test, it took 35 seconds as follow:

The respond was at a very slow rate when under load, even though there are no more than 10 user data.

When redis caching is applied, 100 load tests in the same environment are passed in 0.2 seconds, as follows:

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

**8.3.2. Backend**