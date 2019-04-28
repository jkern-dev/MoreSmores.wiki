* `Root`
  * `App`
    * `Header`
    * (content component)
    * `Footer`

Following routes will be defined in `App` and render between `NavBar` and `Footer`.

* `/`
  * `HipCamp`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignupForm`
* `/users/:userId`
  * `ProfileComponent`
* `/users/:userId/edit`
  * `SignupForm`
* `/tentfind`
  * `SiteIndex`
    * `SiteIndexItem`
* `/tentfind/:siteId`
  * `SiteShow`
  * `ReviewIndex`
    * `ReviewItem`
* `/tentcreate/new`
  * `SiteForm`
* `/tentfind/:siteId/edit`
  * `SiteForm`
* `/tentcreate/:siteId/new`
  * `SpotForm`
* `/tentcreate/:siteId/:spotId/edit`
  * `SpotForm`
* `/tentfind/:siteId/edit`
  * `SiteForm`
* `/booking`
  * `BookingForm` 
* `/booking/:bookingId`
  * `BookingDetail`
* `/booking/:bookingId/review`
  * `ReviewForm`
* `/booking/:bookingId/review/:reviewId/edit`
  * `ReviewForm`

 


