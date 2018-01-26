---
# Soundcloud Routes
(not sure yet whether to use ids or names for tracks and artists)
## Frontend Routes
+ `/login`
+ `/signup`
+ `/stream` - track feed, homepage
+ `/users/:username` - user profile
+ `/upload` - upload and create a track
+ `/artist/trackname` - track show
+ `/track/trackname/edit` - update a chirp

---

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

### `tracks`
+ `GET /api/chirps` - returns relevant tracks (filtered by `data`/`params`)
+ `GET /api/track/trackname` - returns track
+ `POST /api/chirps` - creates a track
+ `PATCH /api/track/trackname` - edit track info
+ `DELETE /api/track/trackname` - remove a track

### `comments`
+ `GET /api/track/comments` - returns relevant chirps (filtered by `data`/`params`)
+ `GET /api/track/trackname` - returns track
+ `POST /api/tracks` - creates a track
+ `PATCH /api/track/trackname` - edit track info
+ `DELETE /api/track/trackname` - remove a track

### `likes`
+ `POST /api/track/likes` - like a track
+ `DELETE /api/track/likes` - unlike a track