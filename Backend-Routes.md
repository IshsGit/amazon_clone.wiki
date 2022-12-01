# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### users
+ `POST /api/users` - creates new user
+ `GET /api/users/:id` - returns current user
+ `PATCH /api/users/:id` - edit or update current user
+ `DELETE /api/users/:id` - delete current user

### session
+ `POST /api/session` - create new session
+ `DELETE /api/session` - destroy current session

### products
+ `GET /api/products/:id` - returns a specific product

### reviews
+ `POST /api/reviews` - create review
+ `PATCH /api/reviews/:id` - update review
+ `DELETE /api/reviews/:id` - delete review

### cart
+ `POST /api/cart` - add item to cart
+ `GET /api/cart/:id` - return users cart
+ `PATCH /api/cart/:id` - update items in cart
+ `DELETE /api/cart/:id` - delete items in cart