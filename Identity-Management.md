## UI
Every user must undergo the registration process, wherein they will be uniquely identified through a user account created and stored in the system. Upon opening the web application, users can initiate the registration procedure by clicking on the "**Registration**" button, which will seamlessly transition them to the registration form. Within this form, users are required to input their email address and password.

Subsequently, users will be directed to a main page where they can manage their schedule and personal settings such as themes or security configs. 

For the login process, the "**Login**" button is readily accessible when opening the web application. Upon selecting this option, users will be guided to the login form, where they need to provide their email address and password. Following successful login, users will find themselves redirected to a personalized menu display.

Also, the application supports the "**Forgot Password**" functionality using the email integration and account recovery.

Mock-up below may help to understand the Identity process on the front-end side of the our web application.

![image](https://github.com/YuriyKiss/LNUScheduler/assets/55743910/af03b924-781d-4173-878d-a4efc48a985d)


## Domain

**LNUScheduler** application implements ASP.Net Core Identity which is an API that supports user interface (UI) login functionality. Furthermore, it manages users, passwords, profile data, roles, claims, tokens, email confirmation, and more. One of the reasons we chose this approach is that ASP. Net Core identity is widely used and supported within the ASP.Net Core framework with the large of official and non-official documentation.

Identity is configured using our PostgreSQL database to store user names, passwords, and profile data. All user related data is being migrated through the specific Migration process and does not require manual database designing and implementation. 

Requirements for the identity management are described in the [Functional requirements](https://github.com/YuriyKiss/LNUScheduler/wiki/Functional-requirements) document so there is no necessity to duplicate it here. 