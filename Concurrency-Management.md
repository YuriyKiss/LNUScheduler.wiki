This page describes patterns, that will be used to handle concurrency in the project.

# Asynchronous Database Access
To prevent delays for multiple users working with the website simultaneously, access to database will be handled asynchronously.

![Async usage](https://github.com/YuriyKiss/LNUScheduler/assets/74023154/d45f1d72-57b3-4b5a-8f1a-038d5ff5be36)
# Concurrent Database Changes
Considering that different changes to database can happen in the same moment, we consider using isolation level of 'Repeatable reads' to prevent anomalies. As an alternative, we could implicitly create a Read-Write Lock to handle this.
