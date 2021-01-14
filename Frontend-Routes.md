Components

* Root

  * App
    * NavBar
    * main component
    * Footer

Routes

* /
  * Splash

* /login
  * SessionForm

* /signup
  * SessionForm

* /feed
  * PinIndex
    * PinIndexItem

* /users/:userId
  * ProfileComponent
  * BoardIndex
    * BoardIndexItem

* /users/:userId/pins
  * PinIndex
    * PinIndexItem

* /boards/new
  * BoardForm

* /board/:id
  * BoardShow

* /pins/new
  * PinForm

* /pin/:id
  * PinShow