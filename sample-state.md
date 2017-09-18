```js
{
  session: {
    currentUser: {
      id: 1,
      username: “Tom”,
      email: “tom@gmail.com"
    },
    errors: {
    login: ["Incorrect username/ password combination"],
  },
  reviews: {
    1: {
        id: 1,
        guest: “Priya",
        message: “best place"
    },
    2: {
        id: 2,
        guest: "Twinkle",
        message: "Have a good time."
    },
  },
  spots: {
    1: {
      id: 1,
      description: “Brand new place",
      price: 150,
      location: "San Francisco",
      rating: 5,
      images-url: “img-4",
      reviews: [1, 2...]
    },
    2: {
      id: 2,
      description: “Close to union city",
      price: 200,
      location: "San Francisco",
      rating: 5,
      images-url: “img-1",
      reviews: [1, 2...]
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
      to: 7/10/2016
    }
  }
}
```
