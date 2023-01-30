# Security technologies
* Spring Boot Security (JWT, Basic)
* Spring Cloud Vault Config (Token)

# Security
1. Backend modules have a SecurityConfiguration.java file that are used to configure security.
2. Basic authorization is used to access: Backend Actuator, Spring Boot Admin, Eureka Server
3. Token authorization is implemented by Vault and token is provided in docker-compose.yml file
4. JWT tokens are used for Backend user authorization. Those users can have USER, EMPLOYEE, COMPANY_ADMIN roles. An email verification is sent when credentials arrive at /register endpoint
