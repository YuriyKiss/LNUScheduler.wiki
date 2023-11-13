# Description
The **LNU Schedule** application is designed to manage and display schedules for a university environment. This application adopts a **[Model-View-Controller (MVC)](https://learn.microsoft.com/en-us/aspnet/core/mvc/overview?view=aspnetcore-7.0)** architectural pattern with Razor views to facilitate a clear separation of concerns, improve manageability, and enable more efficient development and testing. 
 
The server-side logic is implemented using C#, capitalizing on the robustness of .NET's MVC framework. The use of Razor views (.cshtml files) for the frontend allows the dynamic page generation, blending server code with HTML in a seamless manner. The application adheres to the [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) (Don't Repeat Yourself), [KISS](https://en.wikipedia.org/wiki/KISS_principle) (Keep It Simple, Stupid), and [SOLID](https://en.wikipedia.org/wiki/SOLID) (Single Responsibility, Open-Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion) principles to ensure the codebase is maintainable, modular, and scalable. 
 
For data persistence, **PostgreSQL** serves as the database management system, chosen for its performance, extensibility, and compliance with SQL standards. 

The deployment environment is hosted on **Azure**, leveraging its cloud capabilities for scalability, reliability, and security. 
 
The application's layered architecture supports a clear distinction between the presentation layer (views), the business logic layer, and the data access layer. This separation allows for independent development, testing, and maintenance of each layer, promoting a clean and organized code structure.

![image](https://github.com/YuriyKiss/LNUScheduler/assets/55743910/e83d83e5-7ae2-49e0-9b41-0aa1974834ad)
