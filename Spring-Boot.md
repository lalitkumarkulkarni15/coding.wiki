1. What are the child annotations of @SpringBootApplication?
2. How is @Configuration behaviourally different than @Service and @Component?
3. What happens if you replace @Configuration with @Component?
4. What is meant by Auto Configuration?
5. In how many ways can you load the application properties in the SpringBoot application?
6. What to do if I want to create my own application properties file with name abc.properties? 
7. Explain @PostConstruct? 
8. Explain the concepts of AOP? What is an aspect, pointcut? Joinpoint?
9. List down the actuators and its urls?
10. How the micrometer is used with Spring Boot? How the data is passed to Prometheus?
11. Explain what is isolation levels? What are the different isolation levels available in @Transactional annotation? When to use which one?
12. What is transaction propagation levels? 
13. How to only roll back the transaction for a specific exception?
14. How to set up transaction timeout in @Transactional? What is the default transaction timeout if not set?
15. Can you write @Transactional annotation to a private method?
16. How to use a different web server other than tomcat? 
17. Explain various bean scopes available? When to use which one? Which one is default?
18. What happens if a prototype bean is injected in the singleton bean?
19. What happens if a singleton bean is injected in the prototype bean?
20. What is the use of @LookUp? When is it used?
21. What is the use of @Qualifier? When is it used in which scenario? Explain an example?
22. Why Spring Boot 3 mandatorily requires Java 17? 
23. What is cyclic dependency in Spring? How to avoid it?
24. What is the role of @RefreshScope annotation? Which endpoint in Spring Boot is used to get fresh configuration from config server?
25. What is the significance of annotation @ConditionalOnProperty? Explain with an example? How can we use this property for implementing feature flags?

26. What is the difference between @ControllerAdvice and @RestControllerAdvice?

Ans 26 : @RestControllerAdvice is a combination of @ControllerAdvice + @ResponseBody. @ControllerAdvice usually expects a view resolver if we do not add @ResponseBody. Thus, @RestControllerAdvice is used for REST API and @ControllerAdvice is used for web applications.


27. What is the use of @PostConstruct and @PreDestroy?

28. How to create your own property file and at a specific location in Spring Boot?

29. What are the different ways to inject properties in the Spring Boot application?

30. What is the use of @ConfigurationsPropertiesScan? What is the use of @EnableConfigurationProperties? What is the difference between @ConfigurationPropertiesScan and @EnableConfigurationProperties

31. What happens if a write operation is performed when the @Transactional(readOnly=true)

32. How many beans would be created of a class A if this class is annotated by @RestController? If it is a singleton bean then how concurrent requests to the RestController would be handled by the singleton bean?

33. What are handler interceptors? How are they different from other interceptors?