## HTML
* `GET /` - StaticPagesController#root
## API Endpoints 
**`users`**
* `POST /api/users` - sign up
* `PATCH /api/users` - update account

**`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

**`sites`**
* `GET /api/sites` - return sites
* `GET /api/sites/:id` - return site
* `POST /api/sites` - create a site 
* `PATCH /api/sites/:id` - edit a site
* `DELETE /api/sites/:id` - remove a site

**`bookings`**
* `POST /api/sites/:site_id/bookings` - create a booking
* `PATCH /api/bookings/:id` - edit a booking
* `DELETE /api/bookings/:id` - remove a booking

**`reviews`**
* `POST /api/bookings/:booking_id/reviews` - create a review 
* `PATCH /api/reviews/:id` - edit a review 
* `DELETE /api/reviews/:id` - remove a review 

