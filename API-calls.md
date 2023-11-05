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

### Modify the current second of playback of an episode for a user
`PUT '/update_current_sec/<id_episode>'` \
FormData with fields: 'current_sec'.

### Retrieve the current second of playback of an episode for a user
`GET '/get_current_sec/<id_episode>'` \
No body.\
Returns 'current_sec' of the episode by the user.
