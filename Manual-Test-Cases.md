This page provides a few manual test cases based on [Functional](https://github.com/Shaderock/business-lunch-provider/wiki/Functional-Requirements) and [Nonfunctional](https://github.com/Shaderock/business-lunch-provider/wiki/Nonfunctional-Requirements) requirements and a test plan.

# Manual Test Cases
## 1. User can create a new account
### Preconditions
The user is not logged in and has not created an account before.
### Steps
1. Navigate to the registration page
2. Enter valid user details (email and password)
3. Click on the "Register" button
### Expected result
User should be redirected to the home page and receive a confirmation email with instructions on how to activate their account.

## 2. User can search for food suppliers on the website
### Preconditions
The user is logged in and has accessed the website's search feature.
### Steps
1. Enter a search query in the search bar containing supplier's name or a category which the supplier provides (e.g. "Oliva", "Soup", "Sushi")
### Expected result
A list of suppliers which name contain entered symbols or provide a category which name contains entered symbols

## 3. User can add products to their shopping cart
### Preconditions
The user is logged in, has a company and has accessed the supplier page.
### Steps
1. Select a food option to add to the cart
2. Click on the "Add to cart" button
3. Navigate to the cart page
### Expected result
The product added to the cart should be displayed on the cart page along with the product details, price, total cost and whether this order is valid to be submitted to company admin

## 4. User can update their account information
### Preconditions
The user is logged in and has accessed the account settings page.
### Steps
1. Update the user's personal information (e.g. name, email, phone number)
2. Click on the "Save changes" button
### Expected result
The user's information should be updated and a confirmation message should be displayed.
## 5. User can place an order
### Preconditions
The user is logged in, is an employee or a company admin and has added valid food options to their shopping cart.
### Steps
1. Navigate to the shopping card
2. Click on the "Place order" button
### Expected result
The user should receive an order confirmation with the details of the order and a notification that company admin should process his order

# Basic Test Plan
## Introduction
This test plan covers the testing approach and methodologies to be used to ensure the quality of the web and mobile application for ordering business lunches. The purpose of this application is to provide an efficient and convenient interface for both business lunch delivery companies (suppliers) and companies that order business lunches. This test plan aims to outline the testing activities that will be carried out to ensure the application meets the functional and non-functional requirements and works as expected.

## Test Objectives
* Verify that the application meets the functional and non-functional requirements
* Verify that the application is user-friendly and easy to use
* Verify that the application is reliable and stable
* Verify that the application is compatible with all supported platforms and devices
* Verify that the application is secure and protects sensitive user data
* Verify that the application performance is acceptable under normal and high load conditions
## Test Environment
* Web browsers: Chrome, Firefox, Safari, Edge
* Operating systems: Windows 10, Android 12
* Devices: Desktops, laptops, and smartphones
* Internet connection: Stable broadband connection
Testing Methodology
* Manual testing: Test cases will be executed manually to ensure that the application meets the functional and non-functional requirements.
* Regression testing: Tests will be executed to ensure that new changes or features do not negatively impact existing functionality.
* Exploratory testing: Testers will perform exploratory testing to identify any unexpected behavior or usability issues that were not identified through formal testing.
* Automated testing: Automated testing tools will be used to execute repetitive and time-consuming tests.
## Testing Types
* Functional testing: Test cases will be executed to verify that all functional requirements are met.
* Non-functional testing: Test cases will be executed to verify that all non-functional requirements are met. This includes usability, reliability, compatibility, security, and performance testing.
## Test Deliverables
* Test plan document
* Test cases document
* Test execution report
* Defect report
## Test Schedule
* Test preparation: 1 week
* Test execution: 2 weeks
* Test reporting: 1 week
