
# **User Stories**

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.


### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.


### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page
     * So that I can easily log out to keep my information secure.


## 1. Product
### Create Product
* As a logged in user, I want to be able to create Products
  * When I'm on the `/product/create` page:
    * I can create and submit a new product and sell online
        * So I can categorize and create new products for sale

### Viewing Products

* As a logged or logged out user, I want to be able to view products that are listed
    * When I'm on the `/` page:
        * I can view all recommended products for sale
            * So I can view what I want purchase

* As a logged in user, I want to be able to view specific products that are for sale
    * When I'm on the `/product/:id` page:
        * I can view and interact with that specific product
            * So I can add them to my cart, or take a look at their reviews

### Updating Products

* As a logged in user, I want to be able to update my products by clicking an edit button associated with the product if I have the authority to
    * When I'm on the `/product/:id/edit` page:
        * I can click edit to update information for products I am selling
            * So I can make any changes for that product

### Delete Product
* As a logged in user, I want to be able to delete my products with a delete button for that associated product ONLY if I have the authority to
    * When I'm on the `/product/:id` page:
        * I can click delete to permanently delete a product I am selling
            * So when I no longer need the product I can delete it


## 2. Cart

### Adding to cart
* As a logged in user, I want to be able to add products to my cart
    * When I'm on `/product/:id` page:
        * I can click on a quantity and a buy button
            * So I can add products to my cart
### Viewing the cart
* As a logged in user, I want to be able to view what is in my cart
    * Anywhere I am on the site:
        * I can click on a button to open my cart
            * So I can view what I am planning on ordering
### Updating my cart
* As a logged in user, I want to be able to update the quantity of stuff in my cart
    * On the `/cart` page I can adjust the quantity of items in my cart
        * In case I added too many items into my cart
### Clearing my cart
* As a logged in user, I want to be able to clear my cart
    * On the `/cart` page I can press a "Clear Cart" button that will remove all items in my cart
        * In case I decided I no longer want the items

## 3. Lists

### Viewing my list
* As a logged in user, I want to be able to view stuff I have added to lists
    * On the `/list `page, I can view all of my lists
    * On the `/list/:id` page I can view a specific list
### Creating a list
* As a logged in user, I want to be able to create new lists of stuff
    * On the `/list` or `/list/:id` I can press a 'Create a list' button to create a list
### Edit a list
* As a logged in user, I want to be able to edit unwanted lists
    * On the `/list/:id` page I can click a "Manage list" button that will open a modal that gives options to change info of a list or delete it
        * In case we want to change information or completely remove it

### 4. Reviews

### Viewing reviews
* As a logged in or logged out user, I want to be able to view reviews of a product
    * On a `/product/:id` page, I can view all reviews of that product
        * In case I want to see what other people think before I purchase this product
### Creating a review
* As a logged in user, I want to be able to create a review of a product I have purchased
    * On a `/product/:id` page I can click a button to add a review
        * In case I liked or disliked a product
### Editing a review
* As a logged in user who created a review, I want to be able to edit or delete a review I created
    * On a `/product/:id` or a `/reviews`, I have an option to push a button to edit my review
        * In case I made a mistake in my review or want to remove it


### 5. Orders

### Viewing orders
* As a logged in user, I want to be able to view all or a specific order
    * On a `/order` or `/order/:id` page I can view details of my order
        * In case I want to check the status, transaction, or details of my order
### Editing orders
* As a logged in user, I want to be able to edit an order
    * On a `/order/:id` page, I can adjust certain details like the delivery address or cancel/return my order
        * In case I made a wrong input or I just want to return the order
### Creating an order
* As a logged in user, I want to be able to purchase items in my cart
    * On the `/cart` page, I have the option to purchase all the items in my cart

### Delete an order
* As a logged in user, I want to be able to cancel my order
    * On the `/order/:id` page, I can press the "Cancel order" button to cancel my order
        * In case I ended up not wanting the items
