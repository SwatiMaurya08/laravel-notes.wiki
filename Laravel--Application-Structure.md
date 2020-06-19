## Laravel Application Structure

The application structure is the structure of folders, sub-folders, and files available in the project. Once the project is created in Laravel, the application structure generated

## Laravel's app directory

The app folder is one of the major folders in Laravel as most of the code is written in the app folder. The App folder contains the following sub-folders:

1. Console - Console folder contains the artisan commands required for Laravel. It contains the commands which are declared with the appropriate signature.

2. Exceptions - Exceptions folder contains the various exception handlers. It handles the exceptions thrown by the Laravel project. The Exceptions directory contains the methods that handle the exceptions.

The Exceptions directory contains the file handle.php that handles all the exceptions.

3. Http - The http folder is a sub-folder of the app folder. It has sub-folders such as controllers, middleware, and requests. Laravel follows the MVC architecture, so http includes controllers, views, and requests.

Where,

**Middleware**: It is a sub-folder of the http directory. It provides a filter mechanism and communication between request and response.

**Requests**: It is a sub-folder of http which includes all the requests of an application.

4. Providers - The Providers directory is used to contain all the service providers that are required to register events for core servers and provides configuration for Laravel application.

## Laravel's bootstrap directory

The bootstrap directory holds the files that are required to bootstrap the Laravel application and to configure auto-loading. The bootstrap folder contains a sub-folder cache used for caching a web application. It also contains the file app.php that initializes the scripts required for bootstrap.

## Laravel's config directory

The config's directory contains the various configuration files required for the Laravel application.

## Laravel's Database directory


