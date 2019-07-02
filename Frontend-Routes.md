Frontend components are organized as follows:

* `Root`
* * `App`
* * * `Navbar`
* * * `MainPage`
* * * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
* * `Splash`
* `/login`
* * `SessionForm`
* `/signup`
* * `SessionForm`

* `/dashboard`
* * `TaskSearch`
* * `TasksIndex`

* `/login` - login user
* `/signup` - signup user
* `/dashboard` - logged in homepage
* `/task/new` - task details
* `/task/pick_tasker` - tasker recommendations
* `/task/confirm` - task confirmation