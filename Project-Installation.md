# Technologies used
## Backend
* Spring Boot 3
* PosgreSQL
* Spring Boot Admin 3
* Spring Cloud Eureka Server
* OpenAPI Swagger 3
* Vault
## Frontend
* Vue 3
* Vuetify 3
* npm
* Vite

# How to start project
1. Initialize database as described on [Initialize Database](https://github.com/Shaderock/business-lunch-provider/wiki/Database-Flyway-Migration#initialize-database) page
2. Create TOKEN_VAULT environment variable with any value
3. mvn clean install backend module

## IntelliJ IDEA Ultimate
1. Clone git repository
2. Run [docker-compose.yml](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/docker-compose/dev-apps-only/docker-compose.yml) (if database was installed manually, exclude it from services list)
3. Run DiscoveryApplication.java with **dev** profile
4. Run BackendApplication.java with **dev** profile
5. Run MonitoringApplication.java with **dev** profile
6. Run npm install on frontend module
7. Run npm dev run config on frontend module
8. Connect to http://localhost:4545
## Git / Maven / npm
1. Clone git repository
2. Run [docker-compose.yml](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/docker-compose/dev-apps-only/docker-compose.yml) (if database was installed manually, exclude it from services list)
3. mvn clean install on _discovery_ module
4. spring-boot-maven-plugin: repackage on _discovery_ module
5. spring-boot-maven-plugin: run on _discovery_ module with **dev** profile
6. mvn clean install on _backend_ module
7. spring-boot-maven-plugin: repackage on _backend_ module
8. spring-boot-maven-plugin: run on _backend_ module with **dev** profile
9. mvn clean install on _monitoring_ module
10. spring-boot-maven-plugin: repackage on _monitoring_ module
11. spring-boot-maven-plugin: run on _monitoring_ module with **dev** profile
12. Run npm install on frontend module
13. Run npm dev run config on frontend module

## Apps urls
Use user: admin, password: admin to connect to any service which requires authentication (except Vault - use your TOKEN_VAULT value there)
* Web - http://localhost:4545
* Spring Boot Admin - http://localhost:9999
* OpenAPI Swagger - http://localhost:8080/swagger-ui.html
* Spring Cloud Eureka Server - http://localhost:8761
* Vault - http://localhost:8200

# Test project
* Backend Projects are tested automatically during a _mvn clean install_. Use -DskipTests to skip tests
* Frontend Project is tested by running _npm run test_