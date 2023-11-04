### Create new user
`POST '/user'` \
JSON with fields: 'username', 'email', 'password'.

### Login
`POST '/login'` \
JSON with fields: 'email', 'password'.\
Sets JWT as HttpOnly cookie.

### Logout
`POST '/logout'` \
No body.\
Unsets JWT cookie.

### Create podcast
`POST '/podcasts'` \
FormData with fields: 'cover', 'name', 'description'.\
Returns string 'id' of the newly created podcast.

### Create episode
`POST '/podcasts/<id_podcast>/episodes'` \
FormData with fields: 'audio', 'title', 'description'.\
Returns string 'id' of the newly created episode.
