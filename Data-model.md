## Database design

Current database model is based on SQL language. Team selected **PostgreSQL** as main DBMS for the project. **PostgreSQL** is a powerful, open source object-relational database system that uses and extends the SQL language combined with many features that safely store and scale the most complicated data workloads. The origins of PostgreSQL date back to 1986 as part of the [POSTGRES](https://www.postgresql.org/docs/current/history.html) project at the University of California at Berkeley and has more than 35 years of active development on the core platform.

We are using **Entity Framework Core** as our ORM system.

### Entities
* Student
    * Id (int) – unique user identifier
    * is_notifiable (bool) – determines whether user should be notified about the upcoming events or not
    * email(varchar(255)) – the user's e-mail, it is used for login
    * password (varchar(255)) – the user's password, together with the email, is used to log in to the system
    * phone_number (varchar(10)) - the user's phone number. Used for notification 
    * selected_theme_id (int) - id of specific theme selected by user. Default 0.
* Event
    * id (int) - unique event identifier
    * title (varchar(255)) - event title
    * description (varchar(4096)) - event description
    * place (varchar(4096)) - place of the event
    * start_time (datetimeoffset) - start time of the event
    * end_time (datetimeoffset) - end time of the event
    * event_style_id  (int) - id of the specific event style
    * event_schedule_id (int) - id of the schedule event linked to
* Schedule
    * id (int) - unique schedule identifier
    * student_id (int) - student schedule id
    * title (varchar(256)) - schedule name
* Link
    * id (int) - unique link id
    * address (varchar(1024)) - link of the event
    * event_id (int) - event id
* EventStyle
    * id (int) - unique event style id
    * title (varchar(255)) - event style name
    * fore_color (varchar(6)) - event style text color in HEX format
    * back_color (varchar(6)) - event style background color in HEX format
    * student_id (int) - student event style id
* Theme
    * Id (int) - unique theme identifier
    * title (varchar(255)) - theme name
    * fore_color (varchar(6)) - theme text color in HEX format
    * back_color (varchar(6)) - theme background color in HEX format
    * font (varchar(255)) - text font name
    * font_size (int) - text font size
    * student_id (int) - student theme id

All IDs are created using IDENTITY functionality.


### Entity Relationship Diagram (ERD)

![Blank diagram (1)](https://github.com/YuriyKiss/LNUScheduler/assets/55743910/c806ccfb-c898-4609-8422-35a18b04cffd)

## Data retention policy

The database contains information related to students, events, schedules, links, event styles, and themes. The following outlines the general data retention policy for this database:

1. **Student Data:**
    - Student data will be retained for the duration of the student's active participation in the system.
    - Upon account deletion, all associated data, including email, password, phone number, and selected theme, will be permanently deleted.

2. **Event Data:**
    - Event data will be retained for as long as the corresponding event is relevant.
    - Upon deletion of an event, all associated data, including title, description, place, start time, end time, event style, and event schedule, will be permanently deleted.

3. **Schedule Data:**
    - Schedule data will be retained for as long as the corresponding schedule is relevant.
    - Upon deletion of a schedule, all associated data, including title, will be permanently deleted.

4. **Link Data:**
    - Link data will be retained for as long as the corresponding event is relevant.
    - Upon deletion of an event, all associated links will be permanently deleted.

5. **EventStyle Data:**
    - Event style data will be retained for as long as the corresponding event style is relevant.
    - Upon deletion of an event style, all associated data, including title, fore color, and back color, will be permanently deleted.

6. **Theme Data:**
    - Theme data will be retained for as long as the corresponding theme is relevant.
    - Upon deletion of a theme, all associated data, including title, fore color, back color, font, and font size, will be permanently deleted.

This project involves managing student information, events, schedules, and associated styles and themes. The data retention policy is designed to ensure the responsible handling of user data and compliance with privacy standards:

1. **Data Security:**
    - All data in the database will be secured using appropriate measures to prevent unauthorized access, modification, or disclosure.

2. **Data Access:**
    - Access to the database will be restricted to authorized personnel with a legitimate need for such access.

3. **Data Retention Period:**
    - Data will be retained for the duration of its relevance to the project's objectives.
    - Historical data that is no longer necessary for business or legal purposes will be periodically reviewed and deleted.

4. **Periodic Review:**
    - The data retention policy will be reviewed periodically to ensure alignment with evolving business needs and compliance with applicable laws and regulations.

5. **Deletion of Inactive Accounts:**
    - User accounts that have been inactive for a specified period may be subject to deletion to ensure the database's accuracy and relevance.

6. **Data Disposal:**
    - Upon reaching the end of the retention period, data will be securely and permanently disposed of to prevent unauthorized access.

7. **Legal Compliance:**
    - The data retention policy will adhere to relevant data protection laws and regulations to ensure legal compliance.

This data retention policy is subject to change based on legal requirements, industry standards, and the specific needs of the project. Regular reviews and updates will be conducted to maintain the effectiveness of the policy.

Theme data will be retained for as long as the corresponding theme is relevant.
Upon deletion of a theme, all associated data, including title, fore color, back color, font, and font size, will be permanently deleted.