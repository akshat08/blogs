# 18 questions to ask when choosing a database

A database is used to store data. Each application has its own requirements for its data and for the database it would like to store it in. In this blog, we are going to look at the eighteen questions you must ask yourself when choosing the right destination for your data.

## Durability and Consistency

1. What are the requirements on durability?
2. What are the requirements on consistency?
3. Is the dataset replicated across regions?

## Consistency and Availability

4. What are the requirements on availability?
5. When there is a network partition, do you prefer availability over consistency, or the other way around?

## Latency

6. What are the avg, p50, and p99 latency requirements?

## Traffic

7. What is the distribution between write and read requests?
8. What query patterns are required?
9. What update patterns are required?
10. Do the access patterns change over time?

## Security

11. What are the security requirements?

## Data

12. What is the data model and item size?
13. What is the size of the dataset? How quickly will it grow over time?

## Application

14. How does the application handle duplicate requests or idempotency?
15. What is the language in which the application is written?

## Operations

16. What are the on-call requirements?
17. How much time, money, and headcount can the business spare for operations?

## Analytics

18. What are the business analytics requirements?
