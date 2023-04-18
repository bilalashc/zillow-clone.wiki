# Backend Routes 

## HTML 
+ `GET - StaticPagesController#FrontendIndex`

## API Endpoints

`users`
+ `POST /api/users` - sign up a new user
+ `GET /api/users` - retrieve details of current user

`session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

`listings`
+ `GET /api/listings` - returns relevant listings (filtered by data/params)
+ `GET /api/listings/:id` - view details of a specific listing
+ `POST /api/listings` - creates a listing
+ `PATCH /api/listings/:id` - edit a listing
+ `DELETE /api/listing/:id` - remove a listing

`favorites`
+ `POST /api/users/:user_id/favorites` - add a new favorite listing
+ `DELETE /api/users/:user_id/favorites/:id` - remove a listing from favorites
+ `GET /api/users/:user_id/favorites` - retrieve a list of the current user's favorite properties