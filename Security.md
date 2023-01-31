# Security technologies
* Spring Boot Security (JWT, Basic)
* Spring Cloud Vault Config (Token)

# Security
1. Backend modules have a SecurityConfiguration.java file that are used to configure security.
2. Basic authorization is used to access: Backend Actuator, Spring Boot Admin, Eureka Server
3. Token authorization is implemented by Vault and token is provided in docker-compose.yml file
4. JWT tokens are used for Backend user authorization. Those users can have USER, EMPLOYEE, COMPANY_ADMIN roles. An email verification is sent when credentials arrive at /register endpoint

## Source points (Configuration Beans)
* [Backend](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/backend/src/main/java/com/shaderock/lunch/backend/conf/SecurityConfiguration.java)
* [Monitoring](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/monitoring/src/main/java/com/shaderock/lunch/monitoring/conf/SecurityConfiguration.java)
* [Discovery](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/discovery/src/main/java/com/shaderock/lunch/discovery/conf/SecurityConfiguration.java)