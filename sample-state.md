```JavaScript
{
    entities: {
    listings: {
        1: {
          id: 1,
          address: {
            street: "627 Jackson St",
            city: "San Francisco",
            state: "CA",
            zip: "94110"
          },
          marketStatus: true/false,
          homeValue: 500000,
          rentEstimate: 2000,
          homeOverview: "this house is a steal!",
          authorId: 2,
        },
        2: {
            id: 2,
            address: {
              street: "29 Mission St",
              city: "San Francisco",
              state: "CA",
              zip: "93120"
            },
            marketStatus: true/false,
            homeValue: 600000,
            rentEstimate: 3000,
            homeOverview: "this house is very expensive!",
            authorId: 5,
        },
      },
      users: {
        11: {
          id: 11,
          email: "bilal@gmail.com",       
        },
        25: {
          id: 25,
          email: "ricky@gmail.com",
        }
      },
      favorites: {
          1: {
             id: 1, 
             userId: 11,
             listingId: 1
          }
      }
    },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
    },
    session: { currentUserId: 11 }
  }
