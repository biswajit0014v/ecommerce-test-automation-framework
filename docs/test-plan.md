# Test Plan: SauceDemo

## Objective
Verify that the main user flows of the SauceDemo e-commerce website (login, product browsing, cart, checkout and logout) work correctly, and identify defects through manual and automated testing.
## Scope
In scope: Login, Products page (sorting, product details), Cart, Checkout (information and overview pages), Logout, Menu options
Out of scope: Payment gateway, performance and load testing, security testing

## Test Types
Functional, UI, Negative, Regression, API

## Tools
Selenium, TestNG, RestAssured, Postman, Maven, GitHub Actions
## Environment
Windows 11, Google Chrome 158.0.8127.89
, Java, Eclipse, Maven
## Test Data
Users: standard_user, locked_out_user, problem_user, performance_glitch_user
Password: secret_sauce
Invalid inputs: wrong password, empty username, empty password, empty checkout fields

## Entry and Exit Criteria
Entry: Application is accessible
Exit: All planned test cases executed, critical bugs reported

## Risks
- The website is a public demo and may change without notice
- performance_glitch_user may cause slow responses and timeouts
- problem_user has known defects that can make tests fail