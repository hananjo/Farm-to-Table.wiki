# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users 
* Users can sign up for a new account as well as login and log out 

 * `POST /api/login`
 * `POST /api/signup`
 * `POST /api/logout`

## Products 
* A logged in user can load, add, delete, and update a list of products onto their Etsy account. 
  * `GET /api/products/`
  * `GET /api/products/:id`
  * `POST /api/products/new`
  * `PUT /api/products/:id`
  * `DELETE /api/products/:id`

## Shopping Cart

* A logged in user can load, add, delete, and update products listed in their shopping cart.
  
  * `GET /api/users/:id/cart`
  * `POST /api/products/:id/cart/add`
  * `PUT /api/users/:id/cart`
  * `DELETE /api/users/:id/cart/products/:id`

## Reviews

* A logged in user can leave a review for a product as well as load, delete and update.
 
  * `GET /api/products/:id/reviews`
  * `POST /api/products/:id/reviews`
  * `DELETE /api/reviews/:id`

## Product Images 

* A logged in user can load, add and delete an image for a product 

  * `GET /api/products/:id/image`
  * `POST /api/products/:id/image`
  * `DELETE /api/image/:id`