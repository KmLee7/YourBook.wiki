# Backend Routes

## API Endpoints

`users`
   * ```GET /api/users``` - returns the users information of displayed listing
   * ```POST /api/users``` - sign up
   * ```GET /api/users/:id``` - returns the user information of a user
   * ```DELETE /api/users/:id``` - delete a user

`session`
   * ```POST /api/session``` - log in
   * ```DELETE /api/session``` - log out

`posts`
   * ```GET /api/posts``` - returns relevant posts
   * ```GET /api/posts/:id``` - returns a post
   * ```POST /api/posts``` - creates a post
   * ```PUT /api/posts/:id``` - edit a post
   * ```DELETE /api/posts/:id``` - delete a post

`likes`
   * ```POST /api/likes``` - like a post
   * ```DELETE /api/likes/:id``` - remove like from liked post