# Test Cases: SauceDemo

| Item | Details |
|------|---------|
| Application | https://www.saucedemo.com |
| Tester | Biswajit Sahu |
| Date | 04-12-2026 |
| Browser | Google Chrome (add your version) |
| Test data | standard_user, locked_out_user, problem_user, performance_glitch_user |
| Password | secret_sauce (same for all users) |

## Login

| ID | Module | Title | Steps | Expected Result | Priority |
|----|--------|-------|-------|-----------------|----------|
| TC01 | Login | Valid login | Enter standard_user and secret_sauce, click Login | Products page opens | High |
| TC02 | Login | Wrong password | Enter standard_user and a wrong password, click Login | Error "Epic sadface: Username and password do not match any user in this service" is shown | High |
| TC03 | Login | Empty username | Leave username empty, enter secret_sauce, click Login | Error "Epic sadface: Username is required" is shown | Medium |
| TC04 | Login | Empty password | Enter standard_user, leave password empty, click Login | Error "Epic sadface: Password is required" is shown | Medium |
| TC05 | Login | Locked out user | Enter locked_out_user and secret_sauce, click Login | Error "Epic sadface: Sorry, this user has been locked out." is shown | High |
| TC06 | Login | Invalid username | Enter an unknown username and secret_sauce, click Login | Error message is shown and user stays on the login page | Medium |
| TC07 | Login | Password is case-sensitive | Enter standard_user and Secret_Sauce, click Login | Login fails with an error message | Low |
| TC08 | Login | Logout | Log in, open the menu, click Logout | Login page is shown | High |
| TC09 | Login | Back button after logout | Log in, log out, click the browser Back button | Products page is not accessible | Medium |

## Products

| ID | Module | Title | Steps | Expected Result | Priority |
|----|--------|-------|-------|-----------------|----------|
| TC10 | Products | Sort by name A to Z | Log in, choose Name (A to Z) in the sort dropdown | Products are listed in alphabetical order | Medium |
| TC11 | Products | Sort by name Z to A | Choose Name (Z to A) | Products are listed in reverse alphabetical order | Medium |
| TC12 | Products | Sort by price low to high | Choose Price (low to high) | Cheapest product is shown first | Medium |
| TC13 | Products | Sort by price high to low | Choose Price (high to low) | Most expensive product is shown first | Medium |
| TC14 | Products | Open product details | Click a product name | Product details page opens with name, price and Add to cart button | Medium |

## Cart

| ID | Module | Title | Steps | Expected Result | Priority |
|----|--------|-------|-------|-----------------|----------|
| TC15 | Cart | Add one item | Click Add to cart on any product | Cart badge shows 1 and the button changes to Remove | High |
| TC16 | Cart | Add multiple items | Add two products to the cart | Cart badge shows 2 | Medium |
| TC17 | Cart | Remove item from Products page | Add an item, then click Remove on the same product | Cart badge disappears | Medium |
| TC18 | Cart | Remove item from cart page | Add an item, open the cart, click Remove | Item disappears from the cart | Medium |
| TC19 | Cart | Cart details are correct | Add an item, open the cart | Product name and price match the Products page | Medium |
| TC20 | Cart | Cart after refresh | Add an item, refresh the page | Cart badge still shows the item | Low |

## Checkout

| ID | Module | Title | Steps | Expected Result | Priority |
|----|--------|-------|-------|-----------------|----------|
| TC21 | Checkout | Missing first name | Add an item, click Checkout, leave first name empty, click Continue | Error "Error: First Name is required" is shown | High |
| TC22 | Checkout | Missing last name | Fill first name only, click Continue | Error "Error: Last Name is required" is shown | High |
| TC23 | Checkout | Missing postal code | Fill first and last name, click Continue | Error "Error: Postal Code is required" is shown | High |
| TC24 | Checkout | Overview total is correct | Add two items, complete the checkout form, open the overview page | Total equals item total plus tax | High |
| TC25 | Checkout | Complete order | Fill the checkout form, click Continue, then Finish | Message "Thank you for your order!" is shown | High |
| TC26 | Checkout | Cancel checkout | On the checkout page, click Cancel | User returns to the cart page | Low |

## Menu

| ID | Module | Title | Steps | Expected Result | Priority |
|----|--------|-------|-------|-----------------|----------|
| TC27 | Menu | Reset App State | Add an item, open the menu, click Reset App State | Cart is emptied and the badge disappears | Low |

## Problem User

| ID | Module | Title | Steps | Expected Result | Priority |
|----|--------|-------|-------|-----------------|----------|
| TC28 | Problem User | Product images are unique | Log in as problem_user, view the Products page | Each product shows its own image | Medium |
| TC29 | Problem User | Sorting works | Log in as problem_user, choose any sort option | Products are re-ordered by the chosen option | Medium |
| TC30 | Problem User | Add to cart works | Log in as problem_user, click Add to cart on each product | Each product is added and the badge increases | High |
| TC31 | Problem User | Checkout form keeps input | Log in as problem_user, add an item, fill the checkout form | Each field keeps what was typed | High |

## Summary

| Module | Number of test cases |
|--------|----------------------|
| Login | 9 |
| Products | 5 |
| Cart | 6 |
| Checkout | 6 |
| Menu | 1 |
| Problem User | 4 |
| **Total** | **31** |