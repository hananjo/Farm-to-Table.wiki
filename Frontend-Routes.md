# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`


### Log out page

This page displays a redirect to the homepage 

* `POST /logout`
* `GET /`

### Home page

## `/`

This page displays the most recent Products and their price and ratings, as well as a navigation bar with login/signup or logout buttons. 
* `GET /`
* `GET /products/:id`

### Products Page

## `/products/:id`

This page displays the Product details with its features, price, reviews and ratings, as well as a navigation bar with login/signup or logout buttons.  Each Product has an update and delete button _if it belongs to the currently logged in user_.  Logged in users can add product to cart and also leave a review on this page.

* `GET /products/:id`
* `POST /products/:id/cart/add`
* `POST /products/:id/reviews`
* `DELETE /products/:id/reviews`
* `DELETE /products/:id`

### Listings (Seller)

## `/listings`

This page displays the Products that the user is selling with the pricing & rating, as well as a navigation bar with login/signup or logout buttons.  Each Product has an update and delete button _if it belongs to the currently logged in user_. 

* `GET /listings`
* `POST /products/new
* `PUT /products/:id`
* `DELETE /products/:id`


### Shopping Cart

## `/cart`

## This page displays the products that a user adds to the shopping cart as well as the navigation bar with a login/signup or logout button. Each product has the capability to be added to the cart, as well as being able to be deleted and update (quantity).

* `GET /users/:id/cart`
* `POST /products/:id/cart/add`
* `PUT /users/:id/cart`
* `DELETE /users/:id/cart/products/:id`

### Reviews

## `/products`

## This page displays the products with the corresponding reviews as well as a navigation bar with with a login/signup or logout button. Each logged in user can get all reviews, post a review and delete a review that they created. 

* `GET /products/:id/reviews`
* `POST /products/:id/reviews`
* `DELETE /reviews/:id`

### Product Images

## `/products/:id`

## This page displays an image of the product as well as a navigation bar with a login/signup or logout button. Each logged in user can load, post and delete an image to a product listing. 

* `GET /products/:id/image`
* `POST /products/:id/image`
* `DELETE /image/:id`