# Backend apps
## Security technologies
* Spring Boot Security (JWT, Basic)
* Spring Cloud Vault Config (Token)

## Security
1. Backend modules have a SecurityConfiguration.java file that are used to configure security.
2. Basic authorization is used to access: Backend Actuator, Spring Boot Admin, Eureka Server
3. Token authorization is implemented by Vault and token is provided in docker-compose.yml file
4. JWT tokens are used for Backend user authorization. Those users can have USER, EMPLOYEE, COMPANY_ADMIN roles. An email verification is sent when credentials arrive at /register endpoint

### Source points (Configuration Beans)
* [Backend](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/backend/src/main/java/com/shaderock/lunch/backend/conf/SecurityConfiguration.java)
* [Monitoring](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/monitoring/src/main/java/com/shaderock/lunch/monitoring/conf/SecurityConfiguration.java)
* [Discovery](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/discovery/src/main/java/com/shaderock/lunch/discovery/conf/SecurityConfiguration.java)

# Frontend
## Security Technologies
* JWT token
## Security
1. When a user first enter the app, he can only have an overview of suppliers. Thus, a sign up and sign in are required
2. **Sign Up** is followed by an email confirmation.
* User can not sign up under an already existing email
* User should enter a relatively strong password
* By clicking _VERIFY_ link in the email, a confirmation token is sent to the server what enables user in the system and now he can sign in
3. **Sign In** is followed by entering an email and a password
* Client sends a request to the server which return a JWT token which is saved in browser local storage
* JWT token is the only thing which is stored in local storage, other data is requested (refreshed) on demand
4. Whenever a HTTP 401 (Unauthorized) is received back from the server, it most probably means that JWT token has expired and a sign in is required once again

### Source Points 
* [Router](https://github.com/Shaderock/business-lunch-provider/blob/master/frontend/src/router/index.ts) refreshes user profile data (might have guards in future)
* [Sidebar.vue](https://github.com/Shaderock/business-lunch-provider/blob/master/frontend/src/components/TheSideBar.vue) changes the sidebar controls depending on user role
* [Axios Configuration](https://github.com/Shaderock/business-lunch-provider/blob/master/frontend/src/axios/index.ts) adds a JWT token to every request; checks whether an unauthorized response was received and handles the problem.
* [AuthService.ts](https://github.com/Shaderock/business-lunch-provider/blob/master/frontend/src/services/AuthService.ts) sends requests and receives responses from server related to authentication
* [RoleService.ts](https://github.com/Shaderock/business-lunch-provider/blob/master/frontend/src/services/RoleService.ts) determines role of the user
* [UserService.ts](https://github.com/Shaderock/business-lunch-provider/blob/master/frontend/src/services/UserService.ts) sends requests and receives responses from server related to user data
* [Pinia Stores](https://github.com/Shaderock/business-lunch-provider/blob/master/frontend/src/store/app.ts) contains _useUserStore()_ and _useAuthStore()_ which are used to store requested (refreshed) auth/user data temporarily

### User Roles
1. **Not Signed User** 
* has an overview of all suppliers and what they offer
2. **USER**
* same as Not Signed User
* can be added into a company or supplier organization
3. **EMPLOYEE**
* same as Not Signed User
* is considered a company employee
* can request business lunch
4. **COMPANY_ADMIN**
* same as Employee
* has additional admin features for managed company
* can subscribe on suppliers
5. **SUPPLIER**
* is considered a supplier organization admin
* can create/edit categories, options, accept subscriptions, etc.
6. **SYSTEM_ADMIN**
* controls and manages the overall system (can add/edit companies, users, suppliers, etc.)