When setting up a production server there are a few more steps then a dev environment.
Here is a full guide on setting it up on a server.

What you will need installed on your server
- Mariadb / Mysql
- Node lts (preferably 18)
- npm
- composer
- nginx / apache (this guide covers nginx)
- php-fpm (for handeling php requests


1. Clone the repository in the nginx web directory
```
git clone https://github.com/GekkoJr/Blackbird
```

2. Install dependencies
```
composer install

npm install

npm install -g @soketi/soketi
```

3. Copy ".env example" to ".env"
In the newly created .env set up your database credentials in the database section.
change APP_ENV from local to production and set APP_DEBUG  to false
Set the APP_URL to the url of your server, (example: APP_URL=https://gekko.net)

4. Generate app key and migrate database 
```
# The key is necessary for laravel to work
php artisan key:generate

# creating database
php artisan migrate

```

5. Make sure nginx is configured to use php-fpm
Open your nginx config, by default there should be a section that is commented out with a php-fpm config
Just un comment these lines.
[A more in depth guide](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/Nginx-PHP-FPM-config-example)


6. Make sure your nginx config points towards /public/index.php
There is a great example and explanation on the official laravel docs
[https://laravel.com/docs/10.x/deployment#nginx](https://laravel.com/docs/10.x/deployment#nginx)

7. Build the frontend 
This has to be done every time you pull a new update from git
```
npm run build
```

8. Make sure soketi dos not crash / stop working
Follow the steps in the official soketi documentation on setting up supervisor
[configuring supervisor](https://docs.soketi.app/getting-started/installation/cli-installation#supervisor)


9.  (not strictly needed but should be done)
change the credentials of soket, as it is not secure to use default credentials.
To change these add the necessary variables to .env
[a list of possible variables](https://docs.soketi.app/app-management/array-driver) 

Nice to know
If you need to update your application or do some maintenance you can run the command
```
php artisan down
```
This tells laravel to return a 503 instead of your page being unreachable
when you are done just run 
```
php artisan up
```
to start serving your app again 

### Troubleshooting

If the application does not work at all try turning APP_DEBUG to true and follow the error messages, here is a list of some common ones and their solutions. As always try to google if this does not work.


If you get no errors and nothing loads it is likely that something in the nginx config is wrong and the web server is not pointing users towards /public/index.php


If you  get a bad gateway error you most likely have configured php-fpm wrong. 


If you are getting a file system is read only error:

This happens on some linux distros when php-fpm decides to put the entire /usr directory into read only, where nginx has its web files (only on some distros) To fix this find the settings for the php-fpm process and disable write protection.

