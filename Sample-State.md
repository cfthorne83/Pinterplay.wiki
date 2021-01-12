```{
  entities: {
     users: {
      1: {
        id: 1,
        username: "samplename1",       
      },
      2: {
        id: 2,
        username: "samplename2"
      }
    },
    pins: {
      1: {
        id: 1,
        body: "sampleUrl1",
        pinnerId: 24
      },
      2: {
        id: 2,
        body: "sampleUrl2",
        pinnerId: 89
      },
    },
    boards: {
      1: {
        id: 1,
        title: sampleTitle1
        pins: [3, 8, 27],
        pinnerId: 8,
      },
      2: {
        id: 2,
        title: sampleTitle2
        pins: [3, 76, 21, 55, 37],
        pinnerId: 20,
      },
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
  },
  session: { currentUserId: 68 }
}```