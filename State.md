```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "KyleKoshiyama",
        balance: 100,
        email: 'kylekoshiyama@yahoo.com'
      },
      2: {
        id: 2,
        username: "Kamakazi",
        balance: 500,
        email: 'kylekoshiyama@gmail.com'
      },
      3: {
        id: 3,
        username: "Ayana",
        password_digest: "abcxyz",
        session_token: "abcdefg",
        balance: 1000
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