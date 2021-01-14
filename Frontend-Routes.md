# Components

* Root

  * App
    * NavBar
    * main component
    * Footer

# Routes; will render components between NavBar and Footer

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /feed
  * PinIndex
    * PinIndexItem

pins from user's followed boards/users (** is this needed? same as '/'? **)
/users/:userId

user profile w/ their boards
/users/:userId/boards

user's boards
/users/:userId/pins

user's pins
/boards/new

BoardForm
/board/:id

BoardShow
/pins/new

PinForm
/pin/:id

PinShow