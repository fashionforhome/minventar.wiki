This pages describes all necessary information and steps about Minventar to be able to start/continue developing as well as necessary information for deploying on testing and live systems.

## Installing Minventar
### Requirements
1. [PHP 5.5 or higher](http://php.net/downloads.php)
2. [MongoDB 2.6 or a newer release of MongoDB 2.x](https://www.mongodb.org/downloads)
3. [MongoDB extension for PHP](http://docs.mongodb.org/ecosystem/drivers/php/)
4. [Git](https://git-scm.com/downloads)
5. [Composer](https://getcomposer.org/download/)
6. [npm](https://nodejs.org/en/)

### Configuration for dev system

1. Checkout Minventar from the git repository

    `git clone https://<your_user_name>@bitbucket.org/fashion4home/tool_minventar.git`


2. Navigate into the Minventar directory and install the PHP dependencies using composer and the JavaScript dependencies using npm

 `composer install`

 `cd web`

 `npm install`

3. Configure the credentials for the MongoDB in '\<path_to_minventar\>/app/config/config.yml' under parameters.mongo_connection_string

4. Start the internal webserver of Symfony

    `php app/console server:run`

5. The Minventar now runs and you can check it out under [http://localhost:8000/app_dev.php/minventar](http://localhost:8000/app_dev.php/minventar)

### Configuration for live system

1. Perform steps 1 to 3 of the configuration for dev system
2. Find a web server where Minventar should run on
3. Configure the web root directory of the server to '\<path_to_minventar\>/web'
4. Start the server
5. Minventar should now be accessible under '<web_server_domain>/minventar'