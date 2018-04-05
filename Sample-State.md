## Sample State for Hippocampus

```javascript 

{
  entities: {
    users: {
      1: {
        id: 1,
        username: youknowhu,
        firstName: kimmy,
        lastName: hu,
        imgUrl: './images/abc.jpg',
        zip: '94612',
        createdAt: '03:03:03 03/01/2018' 

        //used to display how long user has been part of the Hippocampus community
      },
      2: {
        id: 2,
        username: simplesample,
        firstName: Simple,
        lastName: Sample,
        zip: '94110',
        imgUrl: './images/simplesample.jpg',
        createdAt: '03:05:03 03/02/2018'
      },
    }, 
    listings: {
      15: {
        id: 15, 
        hostId: 1, 
        title: 'My awesome backyard',
        body: 'You can see the milky way on clear nights and we are a fifteen minute walk from 3 waterfall hikes!',
        dailyCost: 25, 
        isPrivate: true, 
        isCamping: true, 
        allowsPets: true, 
        maxCapacity: 10, 
        checkInAfter: '4 PM'
        checkOutBefore '12 PM', 
        lat: 88.888888,
        lng: 88.888888,
        iconUrl: './images/ghi.jpg'
        listingPhotoIds: [1, 3, 5, 10, 15], 
        listingReviewIds: [3, 5, 6, 8, 17],
        listingBookingIds: [1, 5, 6, 8, 28]
      }, 
    }, 
    bookings: {
      47: {
        id: 47, 
        guestId: 2, 
        listingId: 15, 
        startDate: 04/01/2018, 
        endDate: 04/03/2018, 
        numGuests: 8, 
        totalCost: 50,
        createdAt: '03:03:03 03/01/2018' 
        //used in case of any scheduling conflicts
      },
      557: {
        id: 557, 
        guestId: 23, 
        listingId: 24, 
        startDate: 04/15/2018, 
        endDate: 04/23/2018, 
        numGuests: 3, 
        totalCost: 140,
        createdAt: '03:03:03 03/15/2018' 
      }
    },
    reviews: {
      3: {
        id: 3, 
        userId: 1, 
        listingId: 15, 
        body: 'I loved staying at this campsite. Would highly recommend!',
        createdAt: '03:03:03 03/15/2018'
      }
    },
    listingPhotos: {
       56: {
         id: 56,
         listingId: 40, 
         imgUrl: './images/def.jpg',
         order: 1
       }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    //to be filled in 
  },
  session: {
    currentUser: {
      id: 1,
      username: youknowhu,
      firstName: kimmy,
      lastName: hu,
      imgUrl: './images/abc.jpg'
    }
  }
}
```