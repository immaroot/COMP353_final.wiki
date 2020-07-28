## Issues using encs web server
- When trying to use the `artisan` command (or `php artisan`), the default php cli is PHP 5.5.38 (cli) which will break stuff. To force using PHP 7.2.11 (cli), type `alias php '/encs/pkg/php-7.2.11/root/bin/php'`, type `php -v` to check which version you are now running and now it should use the correct php version.
- Using composer, go to the `final` directory and use it as `php composer.phar`
- Issue loading css and js assets on the server, switch `{{ asset('css/app.css') }}` to `{{ secure_asset('css/app.css') }}` respectfully, since it will not load if it is not in https.
- The `.htaccess` should be changed.