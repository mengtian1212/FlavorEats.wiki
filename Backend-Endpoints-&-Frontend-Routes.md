## Backend Endpoints
| REQUEST | PURPOSE | 
| ------- | ------- | 
| GET   /api/auth/      | Authenticates a user| 
| POST  /api/auth/login | Logs a user in      |
| GET   /api/auth/logout| Logs a user out     |
| POST  /api/auth/signup| Creates a new user and logs them in     |
| GET   /api/auth/unauthorized|  Returns unauthorized JSON when flask-login authentication fails|

## Frontend Routes