This page includes analytics model for our application.
<br>The grid below describes metric names, their type, their appropriate functional requirement and how we can use that metric.

# Analytics model
| #  | Metric Name | Type(Description) | Functional requirement | Usage |
| -  | :---        | :--- | :---                   | :---  |
| 1  | User registered | None | User requirement 2 | Used to track amount of registered users. |
| 2  | User logged in | string(userID)<br>DateTime(time) | User requirement 4, 6 | Used to track retention and churn rate, i.e. how often and for how long do users use the application. |
| 3  | Password restored | string(userID)<br>bool(isSuccess) | User requirement 10 | Used to keep track of suspicious activity per userID. |
| 4  | User log in failure | string(userID)<br>DateTime(time)| User requirement 6 | Used to keep track of suspicious activity per userID. |
| 5  | User logged out | string(userID)<br>DateTime(time) | User requirement 11 | Used to track user time spent in application. |
| 6  | Notification updated | Enum:<br>0 - Email<br>1 - Phone | User requirement 13 | Used to track preferred way of receiving communications. |
| 7  | Password changed | string(userID) | User requirement 15 | Used to track password changes. |
| 8  | Email changed | string(userID) | User requirement 16 | Used to track email changes. |
| 9  | Schedule created | string(userID) | User requirement 21 | Used to track amount of schedules per user. |
| 10 | Schedule deleted | string(userID) | User requirement 20 | Used to track amount of schedules per user. |
| 11 | Event created | string(userID)<br>string(scheduleID) | User requirement 23 | Used to track amount of events per user and per schedule. |
| 12 | Event deleted | string(userID)<br>string(scheduleID) | User requirement 26 | Used to track amount of events per user and per schedule. |
| 13 | Notification sent | string(userID) | User requirement 25 | Used to track amount of notifications users receive. |