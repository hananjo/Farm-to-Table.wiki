# User Stories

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

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Products 

### Create Product

* As a logged in user, I want to be able to post a new Product.
  * When I'm on the `/products/new` page:
    * I can add features (price, description, images, name, etc) and submit a new Product.
      * So that I can share my products to potential buyers.

### Viewing Products

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Products.
  * When I'm on the `/products` page:
    * I can view the most recently posted Products.
      * So that I can browse or purchase items I'm interested in.

* As a logged in _or_ logged out user, I want to be able to view a specific Product and its associated Reviews and features.
  * When I'm on the `/products/:id` page:
    * I can view the content of the Product, as well as the associated Reviews and features. 
      * So that I can browse or purchase by selecting the add button to put in the cart.

### Updating Products

* As a logged in user, I want to be able to edit my Products by clicking an Edit button associated with the Product on the product details or listing page.
  * When I'm on the `/products/:id` or `/listing` page:
    * I can click "Edit" to make permanent changes to Products I have posted.
      * So that I can fix any errors I make in my Products.

### Deleting Products

* As a logged in user, I want to be able to delete my Products by clicking a Delete button associated with the Product on the listing and product details page.
  * When I'm on the  `/products/:id`, or `listings` pages:
    * I can click "Delete" to permanently delete a Product I have posted.
     * So that when the product is sold out, I can go in and delete it 

## Reviews 

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Reviews.
  * When I'm on the `/products/:id` page:
    * I can view the most recently posted Reviews on a product.
      * So that I can see whether I want to buy the product as a buyer

### Creating a Review
* As a logged in user, I want to be able to post a Review on a product.
  * When I'm on the `/products/:id` page:
    * I can add a review and rating for a specific product.
      * So that I can share my opinion on the product I have purchased for other users to see.

### Deleting Products

* As a logged in user, I want to be able to delete my Review by clicking a Delete button associated with the Review on a Product's detail page.
  * When I'm on the  `/products/:id` page:
    * I can click "Delete" to permanently delete a Review I have posted.
      
## Product Images
* As a logged in user, I want to be able to upload and delete images of my product listings by accessing my product's detail page.
 * In `/products/:id` that I own, I should be able to click on either an "Upload Image" button or a "Delete Image" button.
  * Lastly, any user should be able to see a product's images inside `/products/:id` but only the logged in user that owns the product can add or delete product images.

## Shopping Cart

### Viewing the Cart

* As a logged in _or_ logged out user, I want to be able to view my specific cart containing products I added.
  * When I'm on the `/cart` page:
    * I can view all the products I added.
      * So that I can view a separate list of items I want to buy
    * I can click on any product to go to it’s details page
     * So that I can get more details about it
  *When I’m on the ‘/products/:id’ page:
    *I want to be able to add products into my cart
     *So that I can add them to a separate list of items I want to buy

### Updating the Cart

* As a logged in user, I want to be able to edit my cart by changing the quantity
  * When I'm on the `/cart` page:
    * I can change the quantity of each product in my cart
      * So that I can buy more or less of any product

### Deleting Products from the Cart

* As a logged in user, I want to be able to delete my Products from my cart by clicking a Delete button associated with the Product in the cart.
  * When I'm on the `/cart` page:
    * I can delete products from my cart
     * So that I can get rid of products that I change my mind about
