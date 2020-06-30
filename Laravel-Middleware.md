## Middleware

Middleware in Laravel behaves as a layer between the user and the request. It simply means that whenever the user requests to the server, the request is passed through the middleware and then the middleware verifies whether the authentication of the request. After the user's request is authenticated then the request of the user is sent to the backend. Suppose the user’s request is denied authentication, then the middleware will simply redirect the user to the login screen.

Middleware acts as a bridge between a request and a response. It is a type of filtering mechanism.

Middleware can be created by executing the following command −

`php artisan make:middleware <middleware-name>`

### Registering Middleware

We need to register each and every middleware before using it. There are two types of Middleware in Laravel.

* Global Middleware
* Route Middleware

The Global Middleware will run on every HTTP request of the application, whereas the Route Middleware will be assigned to a specific route. The middleware can be registered at app/Http/Kernel.php. This file contains two properties `$middleware` and `$routeMiddleware`. `$middleware` property is used to register Global Middleware and `$routeMiddleware` property is used to register route specific middleware.

