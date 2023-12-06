# Setup guide
By following the next steps you should be able to create an entire laravel-project with working web sockets.
These websockets run with the help of <a href="https://beyondco.de/docs/laravel-websockets/getting-started/installation">BeyondCode Websockets</a> and Pusher.

1. Make sure you’ve downloaded composer
   1. Download: https://getcomposer.org/Composer-Setup.exe 
1. Create laravel project
   1. Run 'composer create-project laravel/laravel your-project-name'
1. Copy/create the following files into your Laravel project
   1. dockerfile: https://github.com/Bash-04/poc-rtc/blob/main/RTC-Laravel/dockerfile
   1. docker-compose.yml: https://github.com/Bash-04/poc-rtc/blob/main/RTC-Laravel/docker-compose.yml 
      1. ‘container_name’ is allowed to be changed to your preferred naming scheme
   1. nginx.conf: https://github.com/Bash-04/poc-rtc/blob/main/RTC-Laravel/nginx.conf 
   1. /config/broadcasting.php: https://github.com/Bash-04/poc-rtc/blob/main/RTC-Laravel/config/broadcasting.php 
   1. /config/app.php: https://github.com/Bash-04/poc-rtc/blob/main/RTC-Laravel/config/app.php 
   1. copy to ‘.env’: https://github.com/Bash-04/poc-rtc/blob/main/RTC-Laravel/.env.example 
1. Open the terminal and change directory to your Laravel project
   1. Run ‘composer i’
   1. Run ‘composer require beyondcode/Laravel-websockets -w’
   1. Run ‘docker-compose up --build -d’
   1. Run ‘docker-compose exec app composer i’
   1. Run ‘docker-compose exec app php artisan vendor:publish --provider="BeyondCode\LaravelWebSockets\WebSocketsServiceProvider" --tag="migrations"'
   1. Run ‘docker-compose exec app php artisan vendor:publish --provider="BeyondCode\LaravelWebSockets\WebSocketsServiceProvider" --tag="config"'
   1. Run 'docker-compose exec app php artisan migrate'
1. Navigate to 'http://localhost/laravel-websockets'
   1. Click connect