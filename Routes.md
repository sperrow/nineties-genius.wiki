# Routes

## Frontend Routes
+ `/login`
+ `/signup`
+ `/home` - homepage
+ `/users/:userId` - user profile
+ `/stories/:storyId` - story show
+ `/tracks/new` - create a track
+ `/tracks/:trackId` - track show
+ `/tracks/:trackId/edit` - update a track
+ `/tracks/:trackId/comment/new` - create a comment
+ `/tracks/:trackId/comment/edit` - update a comment
+ `/tracks/:trackId/annotation/new` - create an annotation
+ `/tracks/:trackId/annotation/edit` - update an annotation

---

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

### `tracks`
+ `GET /api/tracks` - returns relevant track (filtered by `data`/`params`)
+ `GET /api/track/:id` - returns track
+ `POST /api/track` - creates a track
+ `PATCH /api/track/:id` - edit a track
+ `DELETE /api/track/:id` - remove a track

### `comments`
+ `GET /api/comment/:id` - returns comment
+ `POST /api/comment` - creates a comment
+ `DELETE /api/comment/:id` - remove a comment

### `annotations`
+ `GET /api/annotation/:id` - returns annotation
+ `POST /api/annotation` - creates a annotation
+ `PATCH /api/annotation/:id` - edit a annotation
+ `DELETE /api/annotation/:id` - remove a annotation

### `likes`
+ `POST /api/likes` - like a track
+ `DELETE /api/likes` - unlike a track
