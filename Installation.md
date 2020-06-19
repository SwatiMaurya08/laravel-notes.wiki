## Installation


Laravel is an open-source PHP framework, is robust as well as simple to learn. In simpler form, it is an open-source web application development framework written in PHP. It follows a model-view-controller design pattern. 

**Advantages of Laravel**

* Built-in Libraries.
* Built-in CLI.
* Built-in Template engine.
* Modular.
* Migration System.
* Error plus Exception Handling.
* Test Driven Development (TDD).
* Security.
* Follows MVC Architecture.
* Built-in ORM (object-relational mapping).


## Installation steps

Laravel utilizes Composer to manage its dependencies. So, before using Laravel, make sure you have Composer installed on your machine.

For managing dependencies, Laravel uses composer. Make sure you have a Composer installed on your system before you install Laravel.

* **Composer Installation**

**What is Composer?**

Composer is a dependency manager for a PHP programming language that manages the dependencies of PHP software and required libraries. Nils Adermann and Jordi Boggiano developed the Composer. They started development in April 2011 and first it was released on March 1, 2012.

Composer runs through the command line. The main purpose of the composer is to install the dependencies or libraries for an application. The composer also provides the users to install the PHP applications available on the Packagist, where Packagist is the main repository that contains all the available packages.

Composer provides autoloading capabilities for libraries to ease the usage of third-party code.

**Following are some important commands used in Composer:**

1. **require**
The require command is used to add the libraries or packages as a parameter to the file composer.json, and then install it. Suppose I want to add the facebook php SDK in composer.json file.
The given below is the syntax of require command:
```php
{  
      "require":  
      {  
           "facebook/php-sdk": "3.2.*",  
      }  
}  
```

2. **install**

The install command is used to install all the libraries or packages from the composer.json file. This command is used to download all the PHP dependency repositories from the composer.json file.

3. **update**

The update command is used to update all the libraries or packages from the composer.json file based on the versions mentioned in the composer.json file. We can say that the update command updates the dependencies to the latest versions.

4. **remove**

The remove command is used to uninstall the library or package and remove it from the composer.json file.


## Steps to download the Composer:

**Following are the steps to download the Composer:**

Step 1 − Visit the following URL and download composer to install it on your system.

`https://getcomposer.org/download/`

Step 2 − After the Composer is installed, check the installation by typing the Composer command in the command prompt 

`php artisan --version`

Step 3 − Create a new directory anywhere in your system for your new Laravel project. After that, move to path where you have created the new directory and type the following command there to install Laravel.

`composer create-project laravel/laravel –-prefer-dist`

Step 4 − The above command will install Laravel in the current directory. Start the Laravel service by executing the following command.

`php artisan serve`



