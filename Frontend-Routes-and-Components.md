# Frontend Routes
The components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * `(main component goes here)`
    * `Footer`

The following routes, defined in App, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/discover`
  * `BingeIndex`
    * `BingeIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `BoardIndex`
    * `BoardIndexItem`
  * `BingeIndex`
    * `BingeIndexItem`
* `/binges/new`
  * `BingeForm`
* `/Binge/:BingeId`
  * `BingeShow`
* `/Board/:BoardId`
  * `BoardShow`
* `/binge/:bingeId/edit`
  * `BingeForm`
* `/board/:boardId/edit`
  * `BoardForm`