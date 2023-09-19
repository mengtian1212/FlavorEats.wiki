## Backend Endpoints
| REQUEST | PURPOSE |
| ------- | ------- |
| GET    /api/auth/                                           | Authenticates a user | 
| POST   /api/auth/login                                      | Logs a user in       |
| GET    /api/auth/logout                                     | Logs a user out      |
| POST   /api/auth/signup                                     | Creates a new user and logs them in |
| GET    /api/auth/unauthorized                               | Returns unauthorized JSON when flask-login authentication fails |
| GET    /api/users/                                          | Query for all users |
| GET    /api/users/:userId                                   | Query for one user by id|
| PUT    /api/users/userId/address                            | Update user address |
| GET    /api/restaurants                                     | Query for all restaurants   |
| GET    /api/restaurants/newest                              | Query for the last created restaurant  |
| GET    /api/restaurants/:restaurantId                       | Query for a single restaurant by id  |
| GET    /api/restaurants/favorites                           | Query for all restaurants favorited by the current user|
| GET    /api/restaurants/:restaurantId/dishes                | Query for all the menu items for a restaurant  |
| POST   /api/restaurants/new                                 | Create a new restaurant |
| PUT    /api/restaurants/:restaurantId/edit                  | Update a restaurant  |
| DELETE /api/restaurants/:restaurantId/delete                | Delete a restaurant  |
| POST   /api/restaurants/:restaurantId/dishes                | Add a new menu item for a restaurant |
| GET    /api/restaurants/:restaurantId/reviews               | Query for all the reivews for a restaurant |
| POST   /api/restaurants/:restaurantId/reviews               | Add a new reivew for a restaurant |
| GET    /api/restaurants/:restaurantId/orders                | Query for orders and sales volumes during the past 12 months for a restaurant |
| GET    /api/restaurants/:restaurantId/customers             | Query for customers info for a restaurant |
| GET    /api/restaurants/:restaurantId/top-orders            | Query for top orders for a restaurant |
| GET    /api/restaurants/:restaurantId/top-selling-items     | Query for top selling items for a restaurant |
| GET    /api/restaurants/:restaurantId/recent-reviewed-items | Query for recently reviewed menu items for a restaurant|
| PUT    /api/reviews/:reviewId                               | Update a review for a restaurant|
| DELETE /api/reviews/:reviewId                               | Delete a review for a restaurant|
| GET    /api/dishes/recommend              | Query for recommended menu items|
| DELETE /api/dishes/:dishId                | Remove a menu item |
| GET    /api/orders/past                   | Query for all past orders of the current user  |
| GET    /api/orders/past/latest            | Query for the last order placed by the current user  |
| GET    /api/orders/past/:orderId          | Query for a single past order by id  |
| GET    /api/orders/current                | Query for all open orders of the current user  |
| DELETE /api/orders/:orderId               | Remove an order|
| POST   /api/orders/new-item               | Create a new order & add an item to the order |
| PUT    /api/orders/:orderId/checkout      | Checkout a shopping cart |
| POST   /api/orders/:orderId/reorder       | Reorder a past order  |
| DELETE /api/orders/:orderId/items/:itemId | Remove an item from the order |
| PUT    /api/orders/:orderId/items/:itemId | Update an item in an order  |
| POST   /api/orders/:orderId/item-reviews  | Add like/dislikes reviews to order items |
| POST   /api/search/                       | Search |


## Frontend Routes
| ROUTE | COMPONENT|
| ------- | ------- |
| /login  | LoginFormPage |
| /signup | SignupFormPage|
| /restaurants/:restaurantId | SingleRestaurant page|
| /restaurants | MainRestaurants page|
| /orders      | PastOrdersPage|
| /favorites   | FavoritePage  |
| /search      | SearchResults page|
| /checkout    | CheckoutPage  |
| /place-order | PlaceOrderPage|
| /business/restaurant-builder| CreateRestaurant page|
| /business/restaurants       | MyAllRestaurants page|
| /business//:restaurantId    | MyOneRestaurant page|
| /business/:restaurantId/edit| EditRestaurant page |
| /business/:restaurantId/items| My restaurant menu items page|
| /business/:restaurantId/item-builder | CreateItem page|
| /auth                                | PleaseLoginPage|
| /unauthorized                        | UnauthorizedPage|
| /not-found                           | NotFoundPage |
| /loading                             | LoadingPage |
| /                                    | LandingPage |
| *                                    | NotFoundPage|