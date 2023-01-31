```javascript

{
  entities: {
    users: {
        1: {
          id: 1,
          username: "iwontruinyourbnb",
          email: "shrodinger123@gmail.com"
        },
        2: {
          id: 2,
          username: "letmestayatyourplace247",
          email: "pleaseacceptme@gmail.com"
        },
        10: {
          id: 10,
          username: "MrClean",
          email: "MrClean4ever@optonline.net"
        }
    },
    listings: {
        1: {
            id: 1,
            hostId: 1,
            title: "Don't ruin my BNB",
            description: "One of the best airbnbs so don't make a mess!",
            city: "East Meadow",
            state: "NY",
            country: "United States of America",
            zipCode: 13902,
            nightlyPrice: 250,
            numBeds: 2,
            numBedrooms: 2,
            numBathrooms: 3,
            petsAllowed: true
        },
        4: {
            id: 4,
            hostId: 2,
            title: "Bob's",
            description: "Bob's is the greatest airbnb!!",
            city: "Fresh Meadows",
            state: "NY",
            country: "United States of America",
            zipCode: 12451,
            nightlyPrice: 1250,
            numBeds: 7,
            numBedrooms: 5,
            numBathrooms: 10,
            petsAllowed: false
        }
    },
    reservations: {
        12: {
            id: 12,
            userId: 9,
            listingId: 3,
            numGuests: 3,
            startDate: 2021-08-26,
            endDate: 2021-08-30
        },
        11: {
            id: 11,
            userId: 23,
            listingId: 13,
            numGuests: 5,
            startDate: 2020-03-23,
            endDate: 2020-03-30
        }
    },
    reviews: {
        35: {
            id: 35,
            userId: 20,
            listingId: 31,
            rating: 9,
            review: "This place was great, I would definitely recommend!"
        },
        65: {
            id: 65,
            userId: 31,
            listingId: 62,
            rating: 3,
            review: "One of the worst experiences ever, do not book!"
        }
    }
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        searchForm: ["Please fill in all the selections"]
    },
    session: { currentUserId: 21}
}