## Sample State for Hippocampus

```javascript 

{
  entities: {
    users: {
      1: {
        id: 1,
        email: youknowhu@youknowhu.com,
        first_name: kimmy,
        last_name: hu,
        img_url: './images/abc.jpg',
        created_at: '03:03:03 03/01/2018' 
        //used to display how long user has been part of the Hippocampus community
      },
      2: {
        id: 2,
        email: sample@sample.com,
        first_name: Simple,
        last_name: Sample,
        img_url: './images/simplesample.jpg',
        created_at: '03:05:03 03/02/2018'
      },
    }, 
    listings: {
      15: {
        id: 15, 
        host_id: 1, 
        title: 'My awesome backyard',
        body: 'You can see the milky way on clear nights and we are a fifteen minute walk from 3 waterfall hikes!',
        daily_cost: 25, 
        is_private: true, 
        is_camping: true, 
        allows_pets: true, 
        max_capacity: 10, 
        check_in_after: '4 PM'
        check_out_before '12 PM', 
        location_longitude: 88.888888,
        location_latitude: 88.888888,
        listing_photos_ids: [1, 3, 5, 10, 15] 
        //will use listing_photos associations and jBuilder to build this array of ids
      }, 
    }, 
    bookings: {
      47: {
        id: 47, 
        guest_id: 2, 
        listing_id: 15, 
        start_date: 04/01/2018, 
        end_date: 04/03/2018, 
        num_guests: 8, 
        total_cost: 50,
        created_at: '03:03:03 03/01/2018' 
        //used in case of any scheduling conflicts
      },
      557: {
        id: 557, 
        guest_id: 23, 
        listing_id: 24, 
        start_date: 04/15/2018, 
        end_date: 04/23/2018, 
        num_guests: 3, 
        total_cost: 140,
        created_at: '03:03:03 03/15/2018' 
      }
    },
    reviews: {
      3: {
        id: 3, 
        user_id: 1, 
        listing_id: 15, 
        body: 'I loved staying at this campsite. Would highly recommend!',
        created_at: '03:03:03 03/15/2018'
      }
    },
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
      email: youknowhu@youknowhu.com,
      first_name: kimmy,
      last_name: hu,
      img_url: './images/abc.jpg'
    }
  }
}
```