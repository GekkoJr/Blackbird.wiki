This page is a brief overview of where code is located

resources/js
- Contains all pages for displaying data (a view)

resources/css
- Here you will find the color theme and some global styles written in scss

resources/views
- contains app.blade.php which is the root template for vue

routes/web.php
- This handles all routing for the application 

database/migrations 
- migrations that create the database tables

app/models
- models for interaction with the database, relationships are also defined here 

app/Http/Controllers
- Controllers for managing data and views, here you will find files like ChatController which contains functions for interaction with chat.

app/Events
- events for broadcasting to connected clients