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
* `GET /api/listings/:listing_id/bookings` - retrieve all bookings for specific listing
* `POST /api/bookings` - create booking
* `DELETE /api/bookings/:id/` - cancel booking

### **`reviews`**
* `GET /api/listings/:listing_id/reviews` - retrieve all reviews for specific listing
* `POST /api/reviews/` - create review


## Frontend Routes
* `/` - home page
* `/signup` - splash page to sign up
* `/explore` - search page
* `/explore/:location` - search page with specified coordinate parameters
* `/explore/:location/:queryParams` - search page with coordinate params and filter params (e.g. pet friendly camping)
* `/listings/:id` - show page for specific listing
* `/listings/:id/:dateParams` - listings page with specific date params entered for potential booking