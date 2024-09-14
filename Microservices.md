1. What are advantages and disadvantages of microservices?
2. Why do we need an API Gateway in microservices?
3. Why do we need a Service Registry in microservices?
4. Why microservices should be stateless? What would be the impact if microservices are not stateless?
5. Why do we need hysterix circuit breaker?
6. How to achieve distributed logging and tracing in microservices?
7. What are 2 and 3 phase commits?
8. How distributed transactions are handled in microservices?
9. Explain CQRS design pattern in detail.
10. Explain SAGA pattern in detail. What is difference between choreography and orchestration SAGA? 
11. What is rate limiting? How to implement rate limiting in Spring Boot? Why is rate limiting important?
12. What is a blue green deployment technique?
13. Explain 12 factor App in detail?
14. What are the different ways you can implement feature flags? Explain the pros and cons of it?
15. What are the possible security attacks on a microservice? What are the ways to handle those?
16. What is a transactional outbox design pattern in microservices? Which problem does it resolve? Link to the article : https://www.linkedin.com/posts/saurabh-dashora_i-asked-11-developers-and-found-that-8-were-activity-7239520572404027392-0dS3?utm_source=share&utm_medium=member_desktop
17. Nice article on microservices design patterns. https://www.linkedin.com/posts/arslanahmad_microservices-systemdesign-activity-7239925787624148995-L4ka?utm_source=share&utm_medium=member_desktop

Frequently asked in the interviews :- 

1. Lets say we have a microservice with 2 instance. How will you ensure fault tolerance in such scenarios?
2. Lets say we have a microservice and we have a weekend sale, how will you ensure that the microservice takes care of the increased load and traffic on the weekends without vertically scaling or resource wastage?
3. Lets say we have a microservice which has a scheduler with multiple instances. How will you ensure that it will not be picked up by more than one instances? How will you ensure that only one instance of microservice executes the service?
4. Lets say we have microservice which is deployed at multiple geographies. Should it have multiple databases at each location the microservice is deployed? If yes, how will you ensure that all the databases are consistent? How will you have microservice to take care from different geographies? How to design the database in such scenarios?
5. How to use DDD to breakdown a monolithic application to smaller microservices?

