# HTML
* GET / StaticPagesController#root -sign in or sign up for logged out user / feed for logged in user
# API Endpoints
## users
* GET /api/users -returns all users for discover feed
* GET /api/users/:id -user profile
* POST /api/users -sign up
## session
* POST /api/session -log in
* DELETE /api/session -log out
## boards
* GET /api/boards -returns boards(filtered by params)
* GET /api/boards/:id -returns a board
* POST /api/boards -creates a board
* PATCH /api/boards/:id -edits a board
* DELETE /api/boards/:id` -deletes a board
## pins
* GET /api/pins -returns pins based on params
* GET /api/pins/:id -returns a pin
* POST /api/pins -creates a pin
* PATCH /api/pins/:id -edits a pin
* DELETE /api/pins/:id -deletes a pin