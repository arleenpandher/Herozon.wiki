# Backend Routes 

## HTML 
* GET / - StaticPagesController#root

## API Endpoints

### Users
* GET /api/users/id - returns the user profile
* POST /api/users - sign up

### Session
* POST /api/session - log in
* DELETE /api/session - log out

### Products
* GET /api/products - returns the product home page 
* GET /api/products/id - return product specific page 

### Cart
* GET /api/user/id/cart - returns the product home page 


### Reviews 
* GET /api/products/id/reviews - returns the reviews associated with a product
* POST /api/products/id/reviews - create a review for a specific product
* PATCH /api/products/id/reviews/id - edit a review for a specific product
* DELETE /api/products/id/reviews/id - edit a review for a specific product
* GET /api/users/id/reviews - returns the reviews associated with a product that a specific user has posted 


   



 


