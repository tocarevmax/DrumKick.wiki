# DrumKick Routes

## Frontend Routes
+ `/login`
+ `/signup`
+ `/home` - user dashboard
+ `/artists/` - artist search/index
+ `/artists/:artistId` - artist show
+ `/concerts/:concertId` - concert show
---

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `artists`
+ `GET /api/artists` - returns relevant artists (filtered by `data`/`params`)
+ `GET /api/artists/:id` - returns artist
+ `POST /api/artists` - creates an artist

### `concerts`
+ `GET /api/concerts` - returns relevant concerts (filtered by `data`/`params`)
+ `GET /api/concerts/:id` - returns concert
+ `POST /api/concerts` - creates a concert