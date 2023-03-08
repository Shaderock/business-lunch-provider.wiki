This page provides a few manual test cases based on [Functional](https://github.com/Shaderock/business-lunch-provider/wiki/Functional-Requirements) and [Nonfunctional](https://github.com/Shaderock/business-lunch-provider/wiki/Nonfunctional-Requirements) requirements and a test plan.

# Manual Test Cases
## User can create a new account
### Preconditions
The user is not logged in and has not created an account before.
### Steps
1. Navigate to the registration page
2. Enter valid user details (email and password)
3. Click on the "Register" button
### Expected result
User should be redirected to the home page and receive a confirmation email with instructions on how to activate their account.

## Scenario
User can search for food suppliers on the website
### Preconditions
The user is logged in and has accessed the website's search feature.
### Steps
1. Enter a search query in the search bar containing supplier's name or a category which the supplier provides (e.g. "Oliva", "Soup", "Sushi")
### Expected result
A list of suppliers which name contain entered symbols or provide a category which name contains entered symbols

## User can add products to their shopping cart
### Preconditions
The user is logged in, has a company and has accessed the supplier page.
### Steps
1. Select a food option to add to the cart
2. Click on the "Add to cart" button
3. Navigate to the cart page
### Expected result
The product added to the cart should be displayed on the cart page along with the product details, price, total cost and whether this order is valid to be submitted to company admin

## User can update their account information
### Preconditions
The user is logged in and has accessed the account settings page.
### Steps
1. Update the user's personal information (e.g. name, email, phone number)
2. Click on the "Save changes" button
### Expected result
The user's information should be updated and a confirmation message should be displayed.
## User can place an order
### Preconditions
The user is logged in, is an employee or a company admin and has added valid food options to their shopping cart.
### Steps
1. Navigate to the shopping card
2. Click on the "Place order" button
### Expected result
The user should receive an order confirmation with the details of the order and a notification that company admin should process his order

# Test Plan
