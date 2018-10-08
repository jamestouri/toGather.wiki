```JS
{
  entities: {
    users: {
      12: {
        id: 12,
        email: 'james@james.com',
        first_name: 'james',
        last_name: 'touri',
        joined_groups: [2, 4, 6],
        events:[2]
      }
    },
    groups: {
      2: {
        id: 2,
        title: 'ruby miners',
        location: 94133,
        about: 'we mine for rubies',
        category: 'outdoors',
        image: url(image),
      }
    },
    events: {
      2: {
        id: 2,
        title: 'father daughter ruby hunt',
        location: 123456,
        body: 'annual father daughter competition, winner gets a gift certificate to Flinnagan\'s',
        date: 12192009,
        groupId: 2,
        userId: 1,
        image: url(image)
      }
    }
    comments: {
      1: {
        id: 1,
        body: 'hi',
        userId: 2,
        eventId: 1
      },
      2: {
        id: 2,
        body: 'bye',
        userId: 1,
        eventId: 1
      }
    }
    joinGroups: {
      1: {
        id: 1,
        groupId: 1,
        userId: 1
      }
    },
    rsvps: {
      1: {
        id: 1,
        eventId: 5,
        userId: 2
      }
    }
  }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
  },
  session: {currentUserId: 30}
}
```