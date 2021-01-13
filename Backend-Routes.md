# HTML
* GET / StaticPagesController#root -sign in or sign up for logged out user / feed for logged in user
# API Endpoints
## users
* GET /api/users -returns all users for feed
* GET /api/users/:id -user profile
* POST /api/users -sign up
## session
* POST /api/session -log in
* DELETE /api/session -log out
## boards
* GET /api/boards -returns boards (filtered by params)
* GET /api/boards/:id -returns a board
* POST /api/boards -creates a board
* PATCH /api/boards/:id -edits a board
* DELETE /api/boards/:id -deletes a board
## pins
* GET /api/pins -returns pins (filtered by params)
* GET /api/pins/:id -return a pin
* POST /api/pins -create a pin
* PATCH /api/pins/:id -edit a pin
* DELETE /api/pins/:id -delete a pin