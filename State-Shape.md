```{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Kyle Koshiyama",
        balance: 100,
        email: 'kylekoshiyama@yahoo.com',
        backedProjects: [5,6]
      },
      2: {
        id: 2,
        name: "Kamakazi",
        balance: 500,
        email: 'kylekoshiyama@gmail.com',
        backedProjects: [5,6]
      },
      3: {
        id: 3,
        name: "Ayana",
        email: "acb.yoo.com,
        balance: 1000,
        backedProjects: [1,2,3]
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
        media: '123.png',
        backers: [1,2]
      },
      11: {
        id: 11,
        title: 'killer shoes',
        body: 'best way to track politics and neets'
        author_id: 2,
        goal: 50000,
        total: 4600,
        media: 'abc.jpg',
        backers: []
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    backing: ["Not enough funds to back"],
  },
  session: { currentUserId: 12 }
}