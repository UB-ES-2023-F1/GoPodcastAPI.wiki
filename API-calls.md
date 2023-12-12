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
FormData with fields: 'audio', 'title', 'description', 'tags'.\
'tags' must be a string containing all tags separated by '#'.\
Returns string 'id' of the newly created episode.

### Modify the current second of playback of an episode for a user
`PUT '/update_current_sec/<id_episode>'` \
FormData with fields: 'current_sec'.

### Retrieve the current second of playback of an episode for a user
`GET '/get_current_sec/<id_episode>'` \
No body.\
Returns 'current_sec' of the episode by the user.

### Retrieve the different categories of podcasts
`GET '/categories'` \
No body.\
Returns a list of categories.
`[{ id: 1, image_url: 'img1.jpg', title: 'Pop' }, { id: 2, image_url: 'img2.jpg', title: 'Suspense' }]`

### Retrieve all the podcasts.
`GET '/podcasts'` \
No body.\
Returns a list of podcasts.

### Retrieve a single podcast based on its id.
`GET '/podcasts/<id_podcast>'` \
No body.\
Returns a single podcast.

### Retrieve all episodes of a podcast.
`GET '/podcasts/<id_podcast>/episodes'` \
No body.\
Returns a list with all the episodes of the given podcast id

### Retrieve a specific episode.
`GET '/episodes/<id_episode>'` \
Returns a specific episode with the following structure. \
`{id: 1, description: 'example', title: 'example', audio: 'url of audio endpoint',tags:["chill","cooking"] , id_podcast: 1}`

### Retrieve the audio of a given episode.
`GET '/episodes/<id_episode>/audio'` \
No body.

### Retrieve all the popular podcasts.
`GET '/populars'` \
No body.\
Returns a list of popular podcasts.

## Stream Later
### Retrieve stream later
`GET /stream_later`\
No body.\
Returns the episodes in the stream later list of the authenticated user.
```
{
    id: string,
    title: string,
    description: string,
    id_podcast: string,
}[]
```
### Retrieve specific stream_later
`GET /stream_later/<id_episode>`\
No body.\
Returns true if the episode specified is in the stream_later list of the authenticated user.
```
{
    is_liked: bool
}
```
### Add episode to stream later
`POST /stream_later`\
JSON with field `id`, the id of the episode to add.
### Remove episode from stream later
`DELETE /stream_later/<id>`\
No body.

## Favorites
### Retrieve favorites
`GET /favorites`\
No body.\
Returns the podcasts in the favorites list of the authenticated user.
```
{
    id: string,
    name: string,
    description: string,
    summary: string,
    cover: string,
    id_author: string,
    author: {
        id: string
        username: string
    },
    category: string,
}[]
```
### Retrieve specific favorite
`GET /favorites/<id_podcast>`\
No body.\
Returns true if the podcast specified is in the favorites list of the authenticated user.
```
{
    is_favorite: bool
}
```
### Add episode to favorites
`POST /favorites`\
JSON with field `id`, the id of the podcast to add.
### Remove podcast from favorites
`DELETE /favorites/<id>`\
No body.

## Comments
### Retrieve comments of episode
`GET /episodes/<id_episode>/comments`\
No body.\
Return the list of comments of the episode.
```
{
    id: string,
    content: string,
    created_at: string,
    id_episode: string,
    id_user: string,
    replies: {
        id: string,
        content: string,
        created_at: string,
        id_comment: string,
        id_user: string,
        user: {
            id: string,
            username: string,
        },
    }[],
    user: {
        id: string,
        username: string,
    },
}
```
### Add comment to episode
`POST /episodes/<id_episode>/comments`\
JSON with field `content`, with the content of the comment.
### Remove comment from episode
`DELETE /episodes/<id_episode>/comments/<id_comment>` or `DELETE /comments/<id_comment>`\
No body.
### Add reply to comment
`POST /comments/<id_comment>/replies`\
JSON with field `content`, with the content of the reply.
### Remove reply from comment
`DELETE /replies/<id_reply>`\
No body.

## Follows
### Retrieve follows
`GET /follows`\
No body.\
Returns the users being followed by the authenticated user.
```
{
    id: string
    username: string
}[]
```
### Add user to follows
`POST /follows`\
JSON with field `id`, the id of the user to add.
### Remove user from follows
`DELETE /follows/<id>`\
No body.

## Notifications
### Retrieve user notifications
`GET /notifications`\
No body.\
Return the list of notifications of the user.\
The field `object` contains the data of the podcast or episode, whichever applicable.
```
{
    id: string,
    type: "new_podcast" | "new_episode",
    object: any,
}[]
```
### Clear user notifications
`DELETE /notifications`\
No body.

## User Profile
### Retrieve user information
`GET /user/<user_id>`
JSON with field `name`, `bio` and `type` 
(type is user or author based on podcast upload status)

## Retrieve users published podcasts
`GET /my_podcasts`
Returns a list with all the podcasts created by the user

### Return all categories
`GET '/categories'` \
Returns a list with all the categories

### Podcasts of a certain category
`GET '/podcasts/categories/<category>'` \
Returns a list with all the podcasts with category="category"

## Retrieve an episode
`GET '/podcasts/${podcastId}/episodes/${episodeId}'` \
Returns an episode with all attributes.

## Get the information of a user
`GET '/user/<user_id>'` \
Returns id, username, email and verified of the given user

## Get all podcasts created by a user
`GET '/user/created_podcasts/<user_id>'` \
Get a list with all podcasts created by user_id

## Edit podcast information
`PUT '/podcasts/<id_podcast>'` \
Expects body with the data to be changed, and applies the changes

## Edit episode information
`PUT '/episodes/<id_episodes>'` \
Expects body with the data to be changed, and applies the changes

## Delete podcast
`DELETE '/podcasts/<id_podcast>'` \
Also deletes all the linked data, like episodes of the podcast

## Delete episode
`DELETE '/episodes/<id_episode>'` \
Also deletes all the linked data, like the current sec of play of all episodes


