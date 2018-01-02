# Frontend Routes
###

* `/`
  * `/users/:userId`
  * `/shelves/:shelfId`
  * `/books`
    * `/books/:bookId`
    * `/books/:bookId/reviews`

# API / Backend Routes
###
* `session`
  * `POST /session`
  * `DELETE /session`
* `users`
  * `POST /users`
  * `GET /users/:id`
  * `DELETE /users/:id`
* `books`
  * `GET /books`
  * `GET /books/:id`
  * `PATCH /books/:id`
* `shelves`
  * `GET /shelves`
  * `GET /shelves/:id`
  * `POST /shelves`
  * `PATCH /shelves/:id`
  * `DELETE /shelves/:id`
* `reviews`
  * `POST /reviews`
  * `PATCH /reviews/:id`
  * `DELETE /reviews/:id`