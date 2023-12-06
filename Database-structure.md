The database uses 8 tables, 4 of them is standard Laravel tables keeping track of necessary data
- Password reset token: If the user wants their password reset we create a token and store it here
- failed jobs: if we create a queued job and it fails info related to that is stored here for debugging
- migrations: keeps track of tables and their history so we can roll back tables 
- personal access tokens: this is not going to be used unless i get around to creating a mobile app, but this is to keep track of api auth

The 4 other tables are used for the applications user and message data
- users: stores users 
- friendship_user: a intermediary table for the many to many relationships of friendships and users.
- friendships: stores info about groups and friendships
- Messages: stores all the applications messages and the id of the friendship they belong to.

![Database overview](https://cdn.discordapp.com/attachments/1015215843862384671/1181873502064754738/database.png?ex=6582a479&is=65702f79&hm=969f4a205c08ec69cc9bfb249bb7d7a3ec75861290e3165c3da461afdb131bab&)