As a logged-out user
I want to be able to sign into UltiGreen
So that I can view my personal profile

Scenario: User tries to navigate to an UltiGreen page which requires authentication
Given I have a browser opened
When I fill out the search bar with the url of an UltiGreen page which requires authentication
And I press enter
The system does not navigate to the page

Scenario: User does not have an UltiGreen account
Given I do not have an UltiGreen account
And I am on the login page
When I fill out the username and password fields
And I click the login button
The system does not log me into UltiGreen
And an error message says “Incorrect password or username”

Scenario: User logins in with valid credentials
Given I do have an UltiGreen account
And I am on the login page
When I fill out the username and password fields with valid credentials
And I click the login button
The system does log me into UltiGreen
And the dashboard page is displayed

Scenario: User tries to login with invalid credentials
Given I am on the login page
When I fill out the username and password fields with invalid credentials
And I click the login button
The system does not log me into UltiGreen
And an error message says “Incorrect password or username”

Scenario: User tries to login with empty username or password fields
Given I am on the login page
When I do not fill out the username or password fields
The login button is disabled



As a new user
I want to be able to create an UltiGreen account
So that I can have a personal profile

Scenario: User is on the login page
Given I am on the login page
When I click on the sign up button
The registration page is displayed

Scenario: User registers with valid credentials
Given I am on the registration page
When I fill out the required fields with valid credentials
And I click on the register button
The system registers me as a user
And a message says “User created”

Scenario: User tries to register with username which is already in the system
Given I am on the registration page
When I fill out the username field with a value which is already in the system
And I click on the register button
The system does not register me as a user
And an error message says “Account with username already exists”

Scenario: User tries to register with email which is already in the system
Given I am on the registration page
When I fill out the email field with a value which is already in the system
And I click on the register button
The system does not register me as a user
And an error message says “Account with email already exists”

Scenario: User tries to register with empty text fields
Given I am on the registration page
When I do not fill out one or more of the required fields
The register button is disabled

Scenario: User decides not to create an account
Given I am on the registration page
When I click on the back to login button
The login page is displayed


As a logged-in user
I want to create my carbon footprint profile
So that I can know my impact on the environment

Scenario: User wants to create carbon footprint profile
Given I am on the dashboard page
And I have not created my carbon footprint profile
When I click on the “view my carbon footprint” button
The carbon footprint form page is displayed

Scenario: User creates carbon footprint profile with valid inputs
Given I am on the carbon footprint form page
When I fill out the forms with valid inputs
And I click on the “finish” button
The system records my carbon footprint profile
And the carbon footprint profile page is displayed

Scenario: User has created a carbon footprint profile
Given I am on the dashboard page
And I have created my carbon footprint profile
When I click on the “view my carbon footprint” button
The carbon footprint profile page is displayed

Scenario: User tries to create carbon footprint file with invalid inputs
Given I am on the carbon footprint form page
When I fill out the form with invalid inputs
And I click on the “calculate my carbon footprint” button
The system does not record my carbon footprint profile
And an error message displays with information about the invalid fields

Scenario: User wants to view carbon footprint profile

As a logged-in user

I want to view my carbon footprint profile

So that I can see how my work choices impact the environments


Given I am on the dashboard page

And I have calculated my carbon footprint previously

When I click on the “view my carbon footprint” button

The carbon footprint profile page is displayed

## Scenario: User wants to recalculate their carbon footprint

Given I am on the carbon footprint profile page

When I click on the “retake carbon footprint questionnaire” button

And properly fill out the forms for the information I want to update

And I click on the “calculate my carbon footprint” button

The system records my updated carbon footprint profile

And the carbon footprint profile page is displayed

## Scenario: User wants to view green eating options

As a logged-in user

I want to be able to view green eating options

So that I can make more environmentally friendly eating decisions


Given I am on the dashboard page

When I click on the “eat green” button

The green eating page displays

## Scenario: User wants to view green transportation options

As a logged-in user

I want to be able to view green transportation options

So that I can make more environmentally friendly transportation decisions


Given I am on the dashboard page

When I click on the “travel consciously” button

The green transportation page displays

## Scenario: User wants to view recycling locations

As a logged-in user

I want to be able to view recycling locations

So that I can locate recycling bins and know what I can put in them


Given I am on the dashboard page

When I click on the “find recycling locations” button

The recycling page displays



## Scenario: User wants to view reusable eating utensils options

As a logged-in user

I want to be able to view reusable eating utensils options

So that I can make more environmentally friendly eating utensils decisions

Given I am on the dashboard page

When I click on the “reuse dishware and utensils” button

The reusable eating utensils page displays

## Scenario: User logouts of UltiGreen

Given I am on the dashboard page

When I click on the logout button

The systems logs me out of UltiGreen

And the login screen is displayed