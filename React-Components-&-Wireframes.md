## Functional Component Hierarchy
* `Root`
  * `App`
     * `NavBar`
     * `Main`
     * `Footer`

## NavBar
* `NavBar`
  * Components: 
     * `SessionButtonsContainer` + `SessionsButton`
        * State: `session`

***_N.B. All other components will be rendered inside Main (NavBar and Footer remain static on each page)_***

## Session
* `SessionFormContainer` + `SessionForm`
   * Route: `/#/signup` and  `/#/login`
   * State: `errors.login`

![Sessions Wireframe](https://github.com/youknowhu/Hippocampus/blob/master/lib/assets/Wireframe_SessionForm%20(1).png)

## SpotListing
* `SpotListingContainer` + `SpotListing`
   * Route: `/listings/:id/` and `/listings/:id/:dateParams`
   * State: `listings[:id]`

![Spot Listing](https://github.com/youknowhu/Hippocampus/blob/master/lib/assets/Wireframe_SpotListing.png)

## Reviews
* `ReviewsIndexContainer` + `ReviewsIndex`
  * Route: `/listings/:id/` -- reviews are embedded on listings page, do not have their own route.
  * State: `reviews`, `users`
  * Components:
     * `ReviewIndexItem`
        * State: `reviews[:id]`, `users[:id]`

![Reviews](https://github.com/youknowhu/Hippocampus/blob/master/lib/assets/Wireframe_Reviews.png)

## Bookings
* `BookingContainer` + `BookingModule` 
  * Route: `/listings/:id/` and `/listings/:id/:dateParams` -- bookings are embedded on listings page, do not have their own route.
  * State: `listings[:id]`,`bookings`

![Wireframe - Bookings](https://github.com/youknowhu/Hippocampus/blob/master/lib/assets/Wireframe_Booking.png)

## Search
* `SearchContainer` + `Search`
  * Route: `/explore`, `/explore/:location/`, and `/explore/:location/:queryParams` 
  * State: `listings`, `bookings`
  * Components: 
     * `FiltersIndexContainer` + `FiltersIndex`: 
        * Components: 
           *`Filter categories`
               * Components:
                   *`Filter Items`
     * `ListingsIndexContainer` + `ListingsIndex`: 
        * Components: 
            *`ListingsIndexItem`

         
![Wireframe Search](https://github.com/youknowhu/Hippocampus/blob/master/lib/assets/Wireframe_Search.png)

## Homepage
Very few components will be displayed on home page, wireframe below for reference:
  * Route: `/`
  * State: `listings[:id]`
  * Components: `listingIndexItem`

![Wireframe Homepage](https://github.com/youknowhu/Hippocampus/blob/master/lib/assets/Wireframe_HomePage.png)
