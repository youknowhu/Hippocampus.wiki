## HTML
* `GET / StaticPages#root`

## API Endpoints

### **`users`**
* `POST /api/users` - sign up

### **`session`**
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 

### **`listings`**
* `GET /api/listings` - retrieve listings for search page
* `GET /api/listings/:id` - returns single listing

### **`bookings`**
* `GET /api/bookings` - retrieve all bookings for search page
* `GET /api/listings/:listingId/bookings` - retrieve all bookings for specific listing
* `POST /api/bookings` - create booking
* `DELETE /api/bookings/:id` - cancel booking

### **`reviews`**
* `POST /api/reviews/` - create review
* `GET /api/reviews/:id` - return specific review
* `PATCH /api/reviews/:id` - update review
* `DELETE /api/reviews/:id`  - delete review



## Frontend Routes
* `/` - home page
* `/signup` - splash page to sign up
* `/explore` - search page
* `/explore/:location` - search page with specified coordinate parameters
* `/explore/:location/:queryParams` - search page with coordinate params and filter params (e.g. pet friendly camping)
* `/listings/:listingId` - show page for specific listing
* `/listings/:listingId/:reviewId/edit` - edit review
* `/listings/:listingId/:dateParams` - listings page with specific date params entered for potential booking