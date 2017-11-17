# DrumKick Routes

## Frontend Routes
+ `/login`
+ `/signup`
+ `/feed` - artists feed, homepage
+ `/users/:userId` - user profile
+ `/artists/:artistId` - artist show

---

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

### `artists`
+ `GET /api/artists` - returns relevant artists (filtered by `data`/`params`)
+ `GET /api/artists/:id` - returns artist
+ `POST /api/artists` - creates a artist
+ `PATCH /api/artists/:id` - edit a artist
+ `DELETE /api/artists/:id` - remove a artist

### `concerts`
+ `GET /api/concerts` - returns relevant concerts (filtered by `data`/`params`)
+ `GET /api/concerts/:id` - returns concert
+ `POST /api/concerts` - creates a concert
+ `PATCH /api/concerts/:id` - edit a concert
+ `DELETE /api/concerts/:id` - remove a concert