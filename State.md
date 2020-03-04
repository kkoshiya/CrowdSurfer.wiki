```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "KyleKoshiyama",
        password_digest: "abcxyz",
        session_token: "abcdefg",
        balance: 100
      },
      2: {
        id: 2,
        username: "Kamakazi",
        password_digest: "abcxyz",
        session_token: "abcdefg",
        balance: 500
      },
      3: {
        id: 3,
        username: "Ayana",
        password_digest: "abcxyz",
        session_token: "abcdefg",
        balance: 1000
      }
    },
    post: {
      11: {
        id: 11,
        username: "KillerChris",
        title: "frozenEggs",        
      },
      25: {
        id: 25,
        username: "blue_Billy",
        titles: "peepeepooopooo",
        media: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    product: {
      10: {
        id: 10,
        title: "Sick stuff",
        body: 'really really smart way to do stuff',
        author_id: 1,
        goal: 10000,
        total: 500,
        media: '123.png'
      },
      11: {
        id: 11,
        title: 'killer shoes',
        body: 'best way to track politics and neets'
        author_id: 2,
        goal: 50000,
        total: 4600,
        media: 'abc.jpg'
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Post body cannot be blank"],
  },
  session: { currentUserId: 12 }
}