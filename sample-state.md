```js
{

  session: {

    currentUser: {

      id: 1,

      username: “Tom”,

      email: “tom@gmail.com

    },

    errors: [],  

  },
  reviews: {
    1: {
        id: 1

        guest: “Priya",

        message: “best place"
    },
  },
  spots: {
    1: {
      id: 1,
      description: “Brand new place",
      price: 150,
      location: "San Francisco"
      rating: 5,
      images-url: “url",
      reviews: [1, 2...],

    },

    2: {

      id: 2,

      description: “Close to union city",

      price: “200$",

      location: "San Francisco"

      rating: 5,

      images-url: “img-1",

      reviews: {

        id: 2

        author: “Andy",

        body: “Good accomodation"

      }

    }

  },

  bookings: {

    1: {

      id: 1,

      name: “Romie",
      spot_id: 1,
      user_id: 2,

      location: “Santa Monica",

      rating: 4.8,

      description: “Good place to stay."

      from: 1/10/2016,

      to: 7/10/2016,

    }

  }

}
```
