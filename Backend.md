**Backend** side is developed with Java (object oriented language) using a standard architecture pattern known as _Controller-Service-Repository_:
* **Controllers** - contains application logic and passing user input data to service
* **Services** - The middleware between controller and repository. Gather data from controller, performs validation and business logic, and calling repositories for data manipulation.
* **Repositories **- layer for interaction with models and performing DB operations
* **Models **- common Java pojo objects with fields, getters and setters

![](https://www.dariawan.com/media/images/tutorial-spring-logo.width-1024.png)
### `Spring`

The **Spring Framework** provides a comprehensive programming and configuration model for modern Java-based applications - on any kind of deployment platform