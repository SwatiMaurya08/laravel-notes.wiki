## Controller

### Introduction

Instead of defining all of your request handling logic as Closures in route files, you may wish to organize this behavior using Controller classes. Controllers can group related request handling logic into a single class. Controllers are stored in the `app/Http/Controllers` directory.

Note that the controller extends the base controller class included with Laravel. The base class provides a few convenience methods such as the middleware method.

You can define a route to this controller action like so:

`Route::get('user/{id}', 'UserController@show');`

Now, when a request matches the specified route URI, the `show` method on the `UserController` class will be executed. The route parameters will also be passed to the method.

