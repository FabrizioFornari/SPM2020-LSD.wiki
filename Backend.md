**Backend** side is developed with Java (object oriented language) using a standard architecture pattern known as _Controller-Service-Repository_, that allows us to handle api rest endpoints, define all business logic and interact with information store inside the database:
* **Controllers** - contains application logic and passing user input data to service
* **Services** - The middleware between controller and repository. Gather data from controller, performs validation and business logic, and calling repositories for data manipulation.
* **Repositories** - layer for interaction with models and performing DB operations
* **Models** - common Java pojo objects with fields, getters and setters
<br />
<br />
<br />

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/44/Spring_Framework_Logo_2018.svg/1280px-Spring_Framework_Logo_2018.svg.png" width="600">

### `Spring`

The **Spring Framework** is an open-source project that provides a comprehensive programming and configuration model for modern Java-based applications - on any kind of deployment platform. A key element of Spring is infrastructural support at the application level, to quickly deploy a web application: it focuses on the "plumbing" of enterprise applications so that teams can focus on application-level business logic, without unnecessary ties to specific deployment environments.

Spring also offers all components to develop application with different architectural levels, like we mentioned above:
* MVC Controller, Spring components annotated with `@Controller`
* Service Layer, i.e. Spring components annotated with `@Service`
* Data Access Layer, i.e. Spring components annotated with `@Repository`

More info available on the following link: [spring.io](https://spring.io/)
<br />
<br />
<br />

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Apache_Maven_logo.svg/1280px-Apache_Maven_logo.svg.png" width="600">

### `Maven`

Maven is a standard sotfware tool to manage Java-based application, helping us to build a project using its project object model (POM) and a set of plugins that can be added inside it.

Maven addresses two aspects of building software: how software is built, and its dependencies. Unlike earlier tools like Apache Ant, it uses conventions for the build procedure. An XML file describes the software project being built, its dependencies on other external modules and components, the build order, directories, and required plug-ins. It comes with pre-defined targets for performing certain well-defined tasks such as compilation of code and its packaging. Maven dynamically downloads Java libraries and Maven plug-ins from one or more repositories such as the Maven 2 Central Repository, and stores them in a local cache. This local cache of downloaded artifacts can also be updated with artifacts created by local projects.

More info available on the following link: [maven.apache.org](https://maven.apache.org/)
<br />
<br />
<br />

<img src="https://upload.wikimedia.org/wikipedia/commons/9/93/MongoDB_Logo.svg" width="600">

### `MongoDB`

**MongoDB** is an open-source object-oriented NoSQL database, actually one of the most used and powerful in the market. Although we initially thought about using Firebase RealtimeDatabase as central db, then we moved to this one because it would be easier to manage restricted access information for every user and can be installed in premise; on the other hand in this way we lost the realtime update frontend listeners and the backend server will now handle all the traffic for retrieve data. 

MongoDB has also many other features:
* JSON-like documents with optional schemas
* powerful query searches by field, geo-spatial, regular-expression and range query
* provides three ways to perform aggregations between data of different collections
* provides high availability with replica sets (also with free plan)
* scales horizontally using sharding

More info available on the following link: [mongodb.com](https://www.mongodb.com/)

