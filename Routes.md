# Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* GET /api/users - gets the user information for the user show page
* POST /api/users - creates user
* DELETE /api/users - Deletes user
### session
* POST /api/session - log in
* DELETE /api/session - log out
### Projects
* GET /api/projects - returns all projects, only including information needed for the index page
* GET /api/projects/:id - returns all project data
* POST /api/projects - creates a project
* PATCH /api/projects/:id - updates a project
* DELETE /api/projects/:id - removes a project
### likes
* POST /api/projects/:project_id/likes - like a project
* DELETE /api/projects/likes - unlike a project
### comments
* POST /api/projects/:project_id/comments - add a comment
* DELETE /api/projects/comments - delete a comment
### Frontend Routes
* /    -homepage: shows all posted projects
* /login
* /signup
* /users/:userId - user profile page
* /projects/new - create a project
* /projects/:projectId - show a project
* /projects/:projectId/edit - edit a project
