### Important folders / files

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

### Realtime communication 
The realtime communication that Blackbird uses is powered by websockets. When a user sends a message the application sends a post request to /message/send this is handled by the ChatController where the send message function saves it to the database and dispatches the SendMessage event. This event is then broadcast. This broad cast is in the form of a websocket channel with the name ws.{channel_id}. When this reaches the user we update the array of messages and with the help of Vue reactivity this gets displayed to the user.

A message that is sent via websockets looks like this 
```
{
id,
username,
message,
created_at,
}
```

### Inifity scroll
when the user is scrolling up and gets close to the top, we start to load new messages. this is done by sending a request to /message/get/{channel}/{skip}. skip is the amount of messages we have already loaded, and channel is the id of the current chat channel. If the user sends a message we run scrollToBottom() so they can read their message and other responses. The users is only autoscrolled down to the bottom when a new messages cones in if they are already at the botton