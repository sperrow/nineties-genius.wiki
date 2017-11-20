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
+ `/tracks/:trackId/annotation/new` - create an annotation
+ `/tracks/:trackId/annotation/edit` - update an annotation
+ `/albums/new` - create a album
+ `/albums/:albumId` - album show
+ `/albums/:albumId/edit` - update a album
+ `/artists/new` - create a artist
+ `/artists/:artistId` - artist show
+ `/artists/:artistId/edit` - update a artist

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

### `comment_likes`
+ `POST /api/comment_likes` - like a comment
+ `DELETE /api/comment_likes` - unlike a comment

### `annotation_likes`
+ `POST /api/annotation_likes` - like an annotation
+ `DELETE /api/annotation_likes` - unlike an annotation

### `albums`
+ `GET /api/albums` - returns relevant album (filtered by `data`/`params`)
+ `GET /api/album/:id` - returns album
+ `POST /api/album` - creates a album
+ `PATCH /api/album/:id` - edit a album
+ `DELETE /api/album/:id` - remove a album

### `artists`
+ `GET /api/artists` - returns relevant artist (filtered by `data`/`params`)
+ `GET /api/artist/:id` - returns artist
+ `POST /api/artist` - creates a artist
+ `PATCH /api/artist/:id` - edit a artist
+ `DELETE /api/artist/:id` - remove a artist