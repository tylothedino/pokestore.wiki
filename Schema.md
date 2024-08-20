# Database Schema and Backend Routes

## Database Schema
![image](https://github.com/user-attachments/assets/918acca7-4f1d-4191-b772-81315c86cc7b)

## Backend Routes
### Users

`GET /api/users/:id`
* Returns the information for one user

`PUT /api/users/:id`
* Edits the information for one user

### Sessions
`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
*Logs in a user

`DELETE /api/auth/`
* Logs out a user

### Products
`GET /api/products/`
* Returns the information for all products

`POST /api/product/`
* Creates a new product

`GET /api/product/:id`
* Returns the information for one product

`GET /api/product/category/:id`
* Returns the information for all products by category

`PUT /api/product/:id`
* Edits the information for one product

`DELETE /api/product/:id`
* Deletes a product

`POST /api/product/:id/review/`
* Creates a new review for a specific product

### Cart
`GET /api/cart/`
* Returns the information for cart

`PUT /api/cart/`
* Add products and clear the cart

### Orders
`GET /api/orders/`
* Returns the information for all orders

`POST /api/order/`
* Creates a new order

`GET /api/order/:id`
* Returns the information for one order

`PUT /api/order/:id`
* Update the status on an order

`DELETE /api/order/:id`
* Cancel orders before they are processed or shipped
### Review

`POST /api/product/:id/review/`
* Creates a new review for a specific product

`GET /api/review/`
* Returns the information for all reviews

`GET /api/product/:id`
* Returns the reviews for one product

`PUT /api/review/:id`
* Edits the information for a review

`DELETE /api/review/:id`
* Deletes a review


### List

`POST /api/list/`
* Creates a new list

`GET /api/list/:id`
* Returns the information for one list

`PUT /api/list/:id`
* Edits the information for one list

`DELETE /api/list/:id`
* Deletes a list





