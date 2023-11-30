This project uses a few different technologies, before starting it is recommended to at least have some familiarity with them.

- <a href='https://laravel.com/'>Laravel as a backend</a>
- <a href='https://vuejs.org/'>VueJs as the frontend</a>
- <a href='https://inertiajs.com/'>Inertia js for communication between frontend and backend</a>
- <a href='https://docs.soketi.app/'>Soketi (websockets)</a>

When you are ready to start developing follow these steps to set up your dev enviorment 

Before we begin setting up make sure you have these things installed 
- Composer
- npm
- NodeJs 18 lts
- php (preferably also added to PATH)

1. clone this repository
``` 
git clone https://github.com/GekkoJr/Blackbird
```

2. Install dependencies 
```
// Node modules
npm install

// Composer vendors 
composer install

// soketi 
npm install -g @soketi/soketi
```

3. Copy .env example to .env
In this file you will need to fill out your environmental variables, by default this should be fine except for
the ones related to your databse, here you will need to insert your database credentials


4. Create the database 
```
// this command creates the necessary tables 
php artisan migrate
```

5. Starting the servers
```
// vite dev server
npm run dev

// laravel dev server
php artisan serve 

// starting websockets server 
soketi start
```

Now you have a fully working dev server:)
consider heading over to project overview next


 




