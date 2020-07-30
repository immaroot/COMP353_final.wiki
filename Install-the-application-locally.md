### The minimum requirements
To be able to run a Laravel application locally, you must have a PHP environment and a database like MySQL.
Another way of running the application would be to install Homestead with Vagrant which maintains all the necessary tools and dependencies needed for Laravel [here is the official guide](https://laravel.com/docs/7.x/homestead). This is an "easy" way and will help you develop future web projects easily (not just Laravel), but can be a bit of a hassle to first set up. We will also need composer and npm

### Here are the steps needed to run the application
- Create a database locally. Here we will call it ```comp353db``` to refer to it.
- Make sure you have composer installed. If not, you can download it https://getcomposer.org/download/ (this is to install the dependencies and maintain the versions of the tools needed)
- Pull Laravel/php project from git provider. e.i. Change the current working directory to the location where you want the cloned directory to be made. and pass the command ```$ git clone https://github.com/immaroot/COMP353_final.git ```
- Once done, there is a file needed called ```.env``` in the root directory that will keep all the environment variables necessary to run the application. Now this is not given purposefully since it contains the credentials for the database among other things and is included in the ```.gitignore``` file. All that is needed is to copy the file named ```.env.example``` to ```.env``` and set the needed variables. e.i. ```$ cp .env.example .env```
- We need to change the following variables to your own e.i.
```DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=comp353db
DB_USERNAME=db_user_name
DB_PASSWORD=secret_pass
``` 
In the root directory of the application: 
- run ```$ composer install``` or ```$ php composer.phar install``` to install the needed dependencies.
- run ```$ php artisan key:generate``` to make new key for the app. (will be in ```.env``` under the ```APP_KEY=``` variable.
- run ```$ php artisan migrate``` to make the new tables needed to run.
- run ```$ npm install``` to install js and sass dependencies.
- run ```$ npm run dev``` to compile js and sass.
- run ```$ php artisan serve``` to serve the application to ```localhost:8000``` (this step might not be needed when using [Homestead](https://laravel.com/docs/7.x/homestead)).

### If any problem arises it might be because of these
- If you do a ```git pull``` it might break things. Try these:
  - run ```$ php artisan migrate:fresh``` the tables structures might have changed.
  - run ```$ npm install``` if css or js is broken.
  - run ```$ npm run dev```