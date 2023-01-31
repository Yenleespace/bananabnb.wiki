{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Yen",
        lastName: "Lee",
        email: "yenny0104@gmail.com",
      },
      2: {
        id: 2,
        firstName: "Victor",
        lastName: "Kim",
        email: "tank2705@gmail.com",
      },
      3: {
        id: 3,
        firstName: "Iris",
        lastName: "Lee",
        email: "silveryenyen@gmail.com",
      }
    },
    listings: {
      1: {
        id: 1,
        hostId: 1,
        title: "Experience Hogan by the River",
        description: "Cozy touches in such a STELLAR, special, and remote-feeling location.",
        address: "S of Chapter Hse",
        city: "Cameron",
        state: "Arizona",
        zipCode: "86020",
        price: 215
      },
      2: {
        id: 2,
        hostId: 2,
        title: "Treehouse at Danville",
        description: "Gorgeous, nestled near woods and a farm area with the friendliest goats and donkeys.",
        address: "355 E Main St",
        city: "Geneva",
        state: "Florida",
        zipCode: "32732",
        price: 230
      },
    },
    reservations: {
      1: {
        id: 1,
        userId: 1,
        checkInDate: 2022-03-01,
        checkOutDate: 2022-03-10,
        numGuests: 2,
        listingId:1
      },
    },
    reviews: {
      1: {
        id: 1,
        userId: 2,
        listingId: 1,
        review: "Such a unique experience!",
        rating: 5
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    reservationForm: ["Reservation dates are not valid"]
  },
  session: { currentUserId: 1 }
}