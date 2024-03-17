This page includes the functional and non-functional requirements of the project below.

# Functional requirements for user
| # | Requirement description |
| - | :--- |
| 1 | The unregistered users shall be able to see the Login and Register buttons. |
| 2 | The unregistered users shall be able to create new accounts after pressing the Register button. |
| 3 | Registration page shall include these fields: "First Name", "Last Name", "E-mail", and "Password". |
| 4 | Registration page shall be easily navigated and shall guide users throughout the registration process. |
| 5 | Unregistered users shall be able to log into their account with data used during registration. |
| 6 | The login page shall include "E-mail" and "Password" fields, "Remember me" checkbox, "Log in", "Sign up" and "Forgot password" buttons. |
| 7 | The login page shall inform the user whether the login process was completed successfully or an error has occurred after pressing the "Login" button. |
| 8 | The login page shall propose user sign up whenever an error occurs. |
| 9 | The user shall stay authorized after leaving the website page until he decides to log out himself in case the "Remember me" checkbox was set active during the login process. |
| 10 | User shall be transferred to registration page after pressing the "Sign up" button on login page. |
| 11 | An e-mail that specifies steps to restore password shall be sent to user after pressing "Forgot password" button on log in page. |
| 12 | The registered users shall be able to see "Logout" button and be able to log out after pressing it. |
| 13 | Registered users shall be able to access setting page. |
| 14 | Registered users shall be able to change their notifications option while on settings page. |
| 15 | There shall be two notification options for registered users: using e-mail and using their phone number if user specified the aforementioned phone number. |
| 16 | Registered users shall be able to change their password using their old password while on settings page. |
| 17 | Registered users shall be able to change their e-mail address while on settings page. |
| 18 | Registered users shall be able to add an event template while on settings page. |
| 19 | Registered users shall be able to select any of their existing event templates while on settings page. |
| 20 | Registered users shall be able to delete their account while on settings page. |
| 21 | Registered users shall be able to see list of their existing schedules while on main page. |
| 22 | Registered users shall be able to modify the name of their existing schedules while on main page. |
| 23 | Registered users shall be able to remove their existing schedules while on main page. |
| 24 | Schedule deletion process should ensure users really want to delete said schedule by sending popup message with "Delete" and "Cancel" buttons. |
| 25 | Registered users shall be able to create new schedules while on main page. |
| 26 | Registered users shall be able to see their events in a schedule they have created while on schedule page. |
| 27 | Registered users shall be able to add new events to their schedule while on schedule page. |
| 28 | Event creation page shall include "Date", "Time", "Duration", "Place", "Description" and "Links" fields and a "Notify me" checkbox. |
| 29 | Event creation process shall be clear to users with proper tips on what each field means. |
| 30 | Users shall receive notifications via selected method when event time is coming and "Notify me" checkbox was selected during event creation process. |
| 31 | Users shall be able to modify their events. |
| 32 | Users shall be able to delete their events while on schedule page. |
| 33 | Event deletion process should ensure users really want to delete said event by sending popup message with "Delete" and "Cancel" buttons. |

# Non-Functional requirements
## Performance
| # | Requirement description |
| - | :--- |
| 1 | The application shall load and be usable within 1 second at most. |
| 2 | The system shall be able to support at the very least 500 simultaneous users. |
| 3 | Response time for queries and updates shall be not over 100 ms. |

## Reliability
| # | Requirement description |
| - | :--- |
| 1 | The system shall be operational even if errors have occurred. |
| 2 | The system shall have at least 90% uptime. |
| 3 | Downtime after a critical failure shall not exceed 6 hours. The average period of the downtime shall be between 2 and 6 hours. |

## Usability
| # | Requirement description |
| - | :--- |
| 1 | The user shall see all their changes dynamically. |
| 2 | The interface shall be easy to master without additional hints and allow users to accomplish their goals without errors. |

## Supportability
| # | Requirement description |
| - | :--- |
| 1 | The system shall be available and usable in Google Chrome, Microsoft Edge, Opera, Mozilla Firefox, and Safari browsers. |
| 2 | The system shall be usable on various devices with different screen sizes. |

## Maintainability
| # | Requirement description |
| - | :--- |
| 1 | The system shall be easy to test. |
| 2 | The application shall make use of continuous integration to deploy features and bug fixes rapidly without facing downtimes. |
| 3 | The system shall be properly documented. |

## Security
| # | Requirement description |
| - | :--- |
| 1 | Only authorized users are allowed to make changes in the application. |
| 2 | Users’ passwords shall have the following restrictions: minimal length; and minimal number of digits and letters in the password. |
| 3 | User access permissions for applications may not be changed by anyone. |
| 4 | All external communications between the server and clients must be encrypted. |