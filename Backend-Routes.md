**`users`**
* `GET /api/users` - return user information for User profile
* `POST /api/users` - sign up
* `PATCH /api/users` - update account

**`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

**`sites`**
* `GET /api/sites` - return sites
* `GET /api/sites/:siteId` - return site
* `POST /api/sites` - create a site 
* `PATCH /api/sites/:siteId` - edit a site
* `DELETE /api/sites/:siteId` - remove a site

**`spots`**
* `GET /api/sites/:siteId/spots` - return spots for a site
* `POST /api/sites/:siteId/spots` - create a spot 
* `PATCH /api/sites/:siteId/spots/:spotId` - edit a spot
* `DELETE /api/sites/:siteId/spots/:spotId` - remove a spot

**`bookings`**
