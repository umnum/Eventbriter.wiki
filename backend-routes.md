# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed events and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `events`
+ `GET /api/events` - returns relevant events (filtered by `category`/`tags`)
+ `GET /api/events/:id` - returns an event
+ `POST /api/events` - creates an event
+ `PATCH /api/events/:id` - edit an event
+ `DELETE /api/events/:id` - remove an event

### `likes`
+ `GET /api/users/:user_id/likes` - returns a user's liked events
+ `POST /api/events/:event_id/likes` - like an event
+ `DELETE /api/events/:event_id/likes` - unlike an event

### `categories`
+ `GET /api/categories` - returns all categories
+ `GET /api/categories/:id` - returns a category
+ `POST /api/categories` - create a category
+ `DELETE /api/categories` - remove a category

### `tickets`
+ `GET /api/users/:user_id/tickets` - returns purchased tickets
+ `GET /api/tickets/:id` - returns order info for purchased ticket
+ `POST /api/tickets` - purchase a quantity of tickets
+ `PATCH /api/tickets/:id` - edit ticket info (contact/work info)
+ `DELETE /api/events/:id` - remove ticket (if there's a refund policy)

### `keywords`
+ `POST /api/keywords` - create a keyword (keywords allow events to be tagged)
+ `DELETE /api/keywords` - remove a keyword (so an event isn't tagged with the keyword)

### `tags`
+ `GET /api/events/:event_id/tags` - returns tags for an event
+ `POST /api/events/:event_id/tags` - create a tag for an event
+ `DELETE /api/events/:event_id/tags` - remove a tag for an event