# HTML

***

* `GET / StaticPagesController#root`
# API Endpoints

***

# users
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up for a user
# session
* `POST /api/session` - log in user
* `DELETE /api/session` - log out user
# servers
* `GET /api/servers` - returns list of servers 
* `POST /api/servers` - creates and joins a server
* `PATCH /api/servers/:id` - edit a server name
* `DELETE /api/servers/:id` - remove a server
# users_on_servers
* `GET /api/servers/users_on_servers` - get all users on a server
* `POST /api/users_on_servers/:id` - add user to server
* `DELETE /api/users_on_servers/:id` - remove user from server
# Channels
* `GET /api/servers/channels` - returns list of channels on a server
* `GET /api/servers/:server_id/channels/:id` - returns a specific channel on a server
* `POST /api/servers/:server_id/channels` - creates a channel on a server
* `DELETE /api/channels/:id` - removes a channel
# channel_chats
* `GET /api/channels/:channel_id/chats` - gets the current chat log on a server
* `POST /api/channels/:channel_id/chats` - adds a chat message to the chat log
# private_chats
* `GET /api/users/:user_id/private_chats/` - gets the private messages of a user
* `POST /api/users/:user_id/private_chats/`- adds a private message of a user