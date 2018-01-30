---
# Soundcloud Routes
(not sure yet whether to use ids or names for tracks and artists)
## Frontend Routes
+ `/` - shows stream if logged in, else shows login/signup buttons
+ `/login`
+ `/signup`
+ `/stream` - track feed, homepage
+ `/users/:user_id` - user profile
+ `/upload` - upload and create a track
+ `/users/:user_id/tracks/track_id` - track show
+ `/tracks/:track_id/edit` - update a track

---

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `DELETE /api/session` - logout
+ `POST /api/session` - login

### `tracks`
+ `GET /api/tracks` - returns relevant tracks (filtered by `data`/`params`)
+ `GET /api/tracks/:track_id` - returns track
+ `POST /api/tracks` - creates a track
+ `PATCH /api/tracks/track_id` - edit track info
+ `DELETE /api/tracks/track_id` - remove a track

### `comments`
+ `GET /api/tracks/track_id/comments` - returns relevant comments (filtered by `data`/`params`)
+ `GET /api/tracks/:comment_id` - returns comment
+ `POST /api/tracks/:track_id/comments` - creates a comment