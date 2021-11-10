**Backend** side is developed with Java (object oriented language) using a standard architecture pattern known as _Controller-Service-Repository_:
* **Controllers** - contains application logic and passing user input data to service
* **Services** - The middleware between controller and repository. Gather data from controller, performs validation and business logic, and calling repositories for data manipulation.
* **Repositories** - layer for interaction with models and performing DB operations
* **Models** - common Java pojo objects with fields, getters and setters


<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/44/Spring_Framework_Logo_2018.svg/1280px-Spring_Framework_Logo_2018.svg.png" width="600">

### `Spring`

The **Spring Framework** is an open-source project that provides a comprehensive programming and configuration model for modern Java-based applications - on any kind of deployment platform. A key element of Spring is infrastructural support at the application level, to quickly deploy a web application: it focuses on the "plumbing" of enterprise applications so that teams can focus on application-level business logic, without unnecessary ties to specific deployment environments.

Spring also offers all components to develop application with different architectural levels, like we mentioned above:
* MVC Controller, Spring components annotated with `@Controller`
* Service Layer, i.e. Spring components annotated with `@Service`
* Data Access Layer, i.e. Spring components annotated with `@Repository`

More info on this link: [spring.io](https://spring.io/)


<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Apache_Maven_logo.svg/1280px-Apache_Maven_logo.svg.png" width="600">

### `Maven`

Maven is a standard sotfware tool to manage Java-based application, helping us to build a project using its project object model (POM) and a set of plugins that can be added inside it.