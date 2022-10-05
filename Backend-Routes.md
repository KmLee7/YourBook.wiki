# Backend Routes
## HTML
- ```GET /``` - ```StaticPagesController#root```
```//home page```
## API Endpoints
```
```users```
   * ```GET /api/users``` - returns the user information of displayed listing and for the User Search feature
   * ```POST /api/users``` - sign up
```
```
```session```
   * ```POST /api/session``` - log in
   * ```DELETE /api/session``` - log out
```
```posts```
   * ```GET /api/posts``` - returns relevant posts
   * ```GET /api/posts/:id``` - returns a post
   * ```POST /api/posts``` - creates a post
   * ```PUT /api/posts/:id``` - edit a post
   * ```DELETE /api/posts/:id``` - delete a post
```likes```
   * ```POST /api/likes``` - like a post
   * ```DELETE /api/likes/:id``` - remove like from liked post