### Create new user
`POST '/user'` \
Required fields: 'username', 'email', 'password'

### Login
`POST '/login'` \
Required fields: 'email', 'password'

### Logout
`POST '/logout'` \
Required fields: None

### Create podcast
`POST '/podcasts'` \
Required fields: 'cover', 'name', 'description'

### Create episode
`POST '/podcasts'` \
Required fields: 'audio', 'title', 'description'
