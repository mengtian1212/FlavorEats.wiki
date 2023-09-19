## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, name, password and address on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
    * I would like to be able to search for addresses with autocomplete, simplifying both input and verification processes.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data info.
  * If I enter an address on the landing page, the signup page should store the address and automatically fill in specific fields in the signup form: street address, city, state, and zipcode.
  * The signup button is positioned on the landing page, in the navigation bar when the user is not logged in, and within the user menu accessible by clicking the menu button located next to the logo.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
  * If I enter an address on the landing page, the login page should save the address, display a welcome message reflecting the updated address, and subsequently update my delivery address after logging in.
  * The login button is positioned on the landing page, in the navigation bar when the user is not logged in, and within the user menu accessible by clicking the menu button located next to the logo.

### Demo User

* As an unregistered and unauthorized user, I want a clearly visible button that I can click after pressing either 'Log In' or 'Sign Up'. This button should allow me to browse the site as a guest without the need to sign up or log in.
  * After I pressed either 'Log In' or 'Sign Up' button:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the user menu accessible by clicking the menu button located next to the logo.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.

### User Menu

* On every page, I want to access my user menu by clicking on the dash button located in the top-left corner, adjacent to the logo.
  * As a user who is logged in:
    * I would like to see my photo and first name as my personal information in the user menu.
    * I would like to be able to click 4 buttons for Orders, Favorites, Manage restaurants, Create new restaurant in the user menu.
    * I would like to be able to click log out button to sign out.
  * As a user who is logged out:
    * I would like to be able to click 3 buttons for Sign up, Log in, and Log in as Demo User in the user menu.

## Restaurants

### View all restaurants
* 

Restaurants
Users should be able to view all restaurants for delivery and pickup.
Users should be able to create a restaurant.
Users should be able to update their restaurant(s).
Users should be able to delete their restaurant(s).

### View a restaurant
* I can see the restaurant preview image on the top.
* I can see the restaurant info: name, address, delivery fee, rating etc. 
* On the 3rd section, I can view menu item types in this restaurant on the left side. I can view all the items in the menu and their likes.
   * Clicking each item, I can read the details of this item. I can adjust the quantity and add this item to my shopping cart.
* On the last section, I can view all the reviews for this restaurant.
* I can click the like button to save this restaurant to my favorates list.


## Homepage

* After successful login, I am redirecting to the `/` page.
* On the nav bar, 
   * I can switch between delivery or pickup method.
   * I can see my delivery address.
   * I can search restaurants by typing restaurant names, dish names.
   * On the right side, I am able to see the number of shopping carts button. Clicking it I can view the list of shopping carts.

* I can see different restaurant categories and its icons. Clicking the icon I can view the search results for the category.
* On the left hand side, I am able to see different sorters and filters. I can filter the list of all the restaurants.
* On the main page, I can see the list of all restaurants and its details. Clicking it will redirect me to the restaurant detail page.



### Restaurant management
* I can fill in a form to populate the description, address, preview image to create a new restaurant.
* In the restaurant manager, I can click add menu items to open up a form to add a new menu item to the restaurant.
* In the restaurant manager, I can click delete restaurant button to delete this restaurant.

## Orders
* I can view the items add to my shopping cart.
* I can create several shopping carts simultaneously.
   * By clicking on the top right shopping cart icons, I can view the list of all my shopping carts.
   * In each shopping cart, I am view the restaurant name, address, all the items, their quantities, and the subtotal price before checkout.
* Clicking on the `...` button I am able to clear this shopping cart.
* Clicking the `Add items` I will close the dropdown menu and go to the restaurant page to continue adding/updating items.
* I can click `Go to checkout` button redirecting me to the checkout page.
* In the checkout page, I am able to update the delivery method, tip and view the order summary and total price for this order.

## Reviews
* In the user menu, I can click the Orders buttons to view all the past orders.
* For each order, I can click to view the restaurant. I can rate my order to submit my reviews including rating, comment for the restaurant and likes/dislikes for dishes in the orders.




