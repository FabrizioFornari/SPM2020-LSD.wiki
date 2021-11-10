**Backend** side is developed with Java (object oriented language) using a standard architecture pattern known as _Controller-Service-Repository_:
* **Controllers** - contains application logic and passing user input data to service
* **Services** - The middleware between controller and repository. Gather data from controller, performs validation and business logic, and calling repositories for data manipulation.
* **Repositories** - layer for interaction with models and performing DB operations
* **Models** - common Java pojo objects with fields, getters and setters


<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/44/Spring_Framework_Logo_2018.svg/1280px-Spring_Framework_Logo_2018.svg.png" width="600">

### `Spring`

The **Spring Framework** provides a comprehensive programming and configuration model for modern Java-based applications - on any kind of deployment platform. A key element of Spring is infrastructural support at the application level: it focuses on the "plumbing" of enterprise applications so that teams can focus on application-level business logic, without unnecessary ties to specific deployment environments.

Spring also offers all components to develop application with different architectural levels, like we mentioned above:
* MVC Controller, Spring components annotated with `@Controller`
* Service Layer, i.e. Spring components annotated with `@Service`
* Data Access Layer, i.e. Spring components annotated with `@Repository`