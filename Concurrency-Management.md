This page describes patterns, that will be used to handle concurrency in the project.

# Asynchronous Database Access
To prevent delays for multiple users working with the website simultaneously, access to database will be handled asynchronously.
We will use Task-Based Asynchronous Pattern to implement this in our project.

![Async usage](https://github.com/YuriyKiss/LNUScheduler/assets/74023154/d45f1d72-57b3-4b5a-8f1a-038d5ff5be36)
# Concurrent Database Changes
When it comes to changes, we can use Lock Patterns or Isolation Levels of Database to prevent simultaneous writes. However, after considering pros and cons of Pessimistic and Optimistic Concurrency, we have decided to use the latter pattern. <br/>As all of the user changes should only affect themselves, it is better to use simpler method with greater scalability. It also will not increase wait time when multiple write requests are handled, as it won't lock the Database.

![image](https://github.com/YuriyKiss/LNUScheduler/assets/74023154/568a085e-61fe-41e1-8bf9-1fddaac9d79e)

