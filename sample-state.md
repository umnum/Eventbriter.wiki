```js
{
entities: {
  users: {
    1: {
      id: 1,
      username: 'Michael',
      email: 'michael@mail.com'
      }
  },
  events: {
    3: {
      id: 3,
      name: 'Cooking Class',
      location: '2640 Steiner St, San Francisco, CA',
      latitude: 37.793906,
      longitude: -122.436340,
      type: 'Class, Training, or Workshop',
      category: 'Family & Education',
      description: 'Welcome to my risotto cooking class!',
      organizerId: 1,
      categoryId: 3,
      startDate: 'October 13, 2020 9:30AM',
      endDate: 'October 13, 2020 12:00PM',
      timezone: 'PDT',
      capacity: 10,
      status: 'On Sale',
      isSoldOut: false,
      startSalesDate: 'October 1, 2020: 12:00PM'
    },
    5: {
      id: 5,
      name: 'Dave Chappelle Live in New York',
      location: '117 MacDougal St, New York, NY',
      latitude: 40.730187,
      longitude: -74.000551,
      type: 'Concert or Performance',
      category: 'Film, Media, & Entertainment',
      description: 'Comedian Dave Chappelle is back for a Halloween performance at the Comedy Cellar',
      organizerId: 1,
      categoryId: 7,
      startDate: 'October 31, 2020 10:30PM',
      endDate: 'November 1, 2020 1:00AM',
      timezone: 'EDT',
      capacity: 100,
      status: 'Sold Out',
      isSoldOut: true,
      startSalesDate: 'October 5, 2020: 12:00PM'
    },
  },
  eventLikes: {
      10: {
    	 id: 1,
         userId: 3,
         eventId: 4
        },
      12: {
          id: 12,
          userId: 1,
          eventId: 17
        },
      22: {
          id: 22,
          userId: 21,
          eventId: 5
        },
      32: {
          id: 32,
          userId: 33,
          eventId: 3
        }
  },
  tickets: {
      31: {
          id: 31,
          userId: 1,
          eventId: 3,
          price: 5.00,
          currency: USD,
          capacity: 10
        },
      27: {
          id: 27,
          userId: 1,
          eventId: 5,
          price: 50.00,
          currency: USD,
          capacity: 100
        }
  },
  categories: {
      1: {
          id: 1,
          name: "Arts"
       },
      2: {
          id: 2,
          name: "Business"
       }
  },
  keywords: {
      21: {
          id: 21,
          name: "halloween"
        },
      19: {
          id: 19,
          name: "comedy"
        },
      77: {
          id: 77,
          name: "cooking"
        }
  },
  tags: {
      13: {
          id: 13,
          keyword_id: 19,
          eventId: 5 
        },
      44: {
          id: 44,
          keyword_id: 77,
          eventId: 3
        },
      81: {
          id: 81,
          keyword_id: 21,
          eventId: 5
        }
  }
 }
}
```