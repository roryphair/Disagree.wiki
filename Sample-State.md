```javascript 

{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Big Lizard Handler",
                servers: [1,2],
                userDms: [2,3]
            },
            2: {
                id: 2,
                username: "Monitor Lizard Roy",
                servers: [1],
                userDms: [1]
            },
            3: {
                id: 3,
                username: "Geeko Fireman",
                servers: [2],
                userDms: [1]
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
        messages: {
            1: {
                body: 'hey'
                author_id: 1,
                },
            2: {
                body: "what do you want? you don't even have a lizard ",
                author_id: 3,
            }
 
        },
      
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
