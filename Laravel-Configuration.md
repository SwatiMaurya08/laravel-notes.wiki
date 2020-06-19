## Laravel Configuration

All of the configuration files for the Laravel framework are stored in the `config` directory.

## Environment Configuration

**laravel environment configuration file** is necessarily desirable for the working context, and it is often advantageous to have unique configuration values based on the environment where the application is running. For instance, you may crave to apply a different cache driver provincially than you do on your production server.

Environment variables are those which render a directory of web services to your web application. All the environment variables are indicated in the .env file which comprises the parameters needed for initializing the configuration.

To address this a shoo-in, Laravel appropriates the DotEnv PHP library by Vance Lucas. In a current

**laravel configuration files installation**, the root directory of your application will include a .env.example file. If you install Laravel through Composer, this file will be renamed as soon as it gets installed to .env. Else you should rename the file manually.

Your .env file should not be allocated to your application's source controller considering each developer/server managing your application could need a diverse environment configuration. Moreover, this would be a redemption hazard in the event an invader obtains entrance to your source control receptacle since any delicate credentials would get revealed.
If you are generating amidst a team, you may envy to proceed including a .env.example file with your application. Through putting place-holder values in the example configuration file, additional or other representative developers regarding your team can undoubtedly understand which environment variables are required to run your application. The variables are needed to run the desired application, you may also produce an .env.testing file, that will revoke the .env file when operating PHPUnit tests or performing Artisan commands with the --env=testing option.

## Environment Variable Types

All variables in your .env files are parsed as strings, so some reserved values have been created to allow you to return a wider range of types from the env() function:

If you need to define an environment variable with a value that contains spaces, you may do so by enclosing the value in double quotes.

`APP_NAME="My Application"`

## Retrieving Environment Configuration

All of the variables listed in this file will be loaded into the $_ENV PHP super-global when your application receives a request. However, you may use the env helper to retrieve values from these variables in your configuration files. In fact, if you review the Laravel configuration files, you will notice several of the options already using this helper:

`'debug' => env('APP_DEBUG', false)`

The second value passed to the env function is the "default value". This value will be used if no environment variable exists for the given key.

## Determining The Current Environment

The current application environment is determined via the APP_ENV variable from your .env file. You may access this value via the environment method on the App facade:

`$environment = App::environment();`

You may also pass arguments to the environment method to check if the environment matches a given value. The method will return true if the environment matches any of the given values:
```php
if (App::environment('local')) {
    // The environment is local
}

if (App::environment(['local', 'staging'])) {
    // The environment is either local OR staging...
}
```

## Accessing Configuration Values

You may easily access your configuration values using the global config helper function from anywhere in your application. The configuration values may be accessed using "dot" syntax, which includes the name of the file and option you wish to access. A default value may also be specified and will be returned if the configuration option does not exist:

`$value = config('app.timezone');`

// Retrieve a default value if the configuration value does not exist...

`$value = config('app.timezone', 'Asia/Seoul');`

To set configuration values at runtime, pass an array to the config helper:

`config(['app.timezone' => 'America/Chicago']);`

## Configuration Caching

To give your application a speed boost, you should cache all of your configuration files into a single file using the `config:cache` Artisan command. This will combine all of the configuration options for your application into a single file which will be loaded quickly by the framework.

You should typically run the `php artisan config:cache` command as part of your production deployment routine. The command should not be run during local development as configuration options will frequently need to be changed during the course of your application's development.

## Maintenance Mode

When your application is in maintenance mode, a custom view will be displayed for all requests into your application. This makes it easy to "disable" your application while it is updating or when you are performing maintenance. A maintenance mode check is included in the default middleware stack for your application. If the application is in maintenance mode, a MaintenanceModeException will be thrown with a status code of 503.

To enable maintenance mode, execute the down Artisan command:

`php artisan down`

You may also provide message and retry options to the down command. The message value may be used to display or log a custom message, while the retry value will be set as the Retry-After HTTP header's value:

`php artisan down --message="Upgrading Database" --retry=60`

Even while in maintenance mode, specific IP addresses or networks may be allowed to access the application using the command's allow option:

`php artisan down --allow=127.0.0.1 --allow=192.168.0.0/16`

To disable maintenance mode, use the up command:

`php artisan up`




