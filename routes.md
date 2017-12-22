# Frontend Routes
###
* `/signup`
* `/login`
* `/`
  * `/users/new`
  * `/users/:userId`
  * `/shelves`
    * `/shelves/:shelfId`
  * `/books`
    * `/books/new`
    * `/books/:bookId`
    * `/books/:bookId/reviews`

# API / Backend Routes
###
* `session`
  * `POST /session`
  * `GET /session`
  * `DELETE /session`
* `users`
  * `POST /users`
  * `GET /users/:id`
  * `DELETE /users/:id`
* `books`
  * `GET /books`
  * `GET /books/:id`
  * `POST /books`
  * `PATCH /books/:id`
* `shelves`
  * `GET /shelves`
  * `GET /shelves/:id`
  * `POST /shelves`
  * `PATCH /shelves/:id`
  * `DELETE /shelves/:id`
* `reviews`
  * `POST /reviews`
  * `GET /reviews/:id`
  * `PATCH /reviews/:id`
  * `DELETE /reviews/:id`