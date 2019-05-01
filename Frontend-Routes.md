* `Root`
  * App
    * Header
    * (content component)
    * Footer

Following routes will be defined in `App` and render between `NavBar` and `Footer`.

* `/`
  * HipCamp
* `/login`
  * LoginForm
* `/signup`
  * SignupForm
* `/users/:userId/edit`
  * SignupForm
* `/sites`
  * SiteIndex
    * SiteIndexItem
* `/sites/:siteId`
  * SiteShow
  * `ReviewIndex`
    * ReviewItem
* `/sites/new`
  * SiteForm
* `/sites/:siteId/edit`
  * SiteForm
* `/booking`
  * BookingForm
* `/booking/:bookingId`
  * BookingDetail
* `/booking/:bookingId/review`
  * ReviewForm
* `/booking/:bookingId/review/:reviewId/edit`
  * ReviewForm