```javascript 

{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Big Lizard Handler",
                serversOnIds: [1,2]
            },
            2: {
                id: 2,
                username: "Monitor Lizard Roy",
                serversOnIds: [1]
            },
            3: {
                id: 3,
                username: "Geeko Fireman",
                serversOnIds: [2]
            }
      },
      servers: {
            1: {
                id: 1,
                name: "Thiccc iguana community",
                admin: 1,
                users: [1,2],
                channels: [1,2],
            },
            2: {
                id: 2,
                name: "Birds N Stuff",
                admin: 1
                users: [1,3]
                channels: [3]
            }
        },
       channels: {
            1: {
                id: 1,
                name: 'nice guys',
                server: 1
            }
            2: {
                id: 2,
                name: 'Best Lizard Chat',
                server: 1
            },
            3: {
                id: 3,
                name: 'Fluffy Birds',
                server: 2
            }
        },
        users_on_server: {
            1: {
                user_id: 1,
                server_id: 1
              },
            2: {
                user_id: 2,
                server_id: 1
            },
            3: {
                user_id: 1,
                server_id: 2
            }
            4: {
                user_id: 3,
                server_id: 2
            }
        },
        private_chats: {
            1: {
                body: 'hey'
                author_id: 1,
                receiver_id: 3
                },
            2: {
                body: "what do you want? you don't even have a lizard ",
                user_id: 2,
                channel_id: 1
            }
  
        },
        channel_chats: {
            1: {
                body: 'Who wants to be my friend'
                user_id: 1,
                channel_id: 1
                },
            2: {
                body: 'No one'
                user_id: 2,
                channel_id: 1
            }
        }
      
    },
    ui: {
      loading: true/false,
      modal: loginScreen
    },
    errors: {
      login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 25 }
  }
```
