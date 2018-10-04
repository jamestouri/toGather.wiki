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
        category: 'outdoors'
      }
    },
    events: {
      2: {
        id: 2,
        title: 'father daughter ruby hunt',
        location: 123456,
        body: 'annual father daughter competition, winner gets a gift certificate to Flinnagan\'s',
        date: 12192009,
        group_id: 2,
        user_id: 1
      }
    }
    comments: {
      1: {
        id: 1,
        body: 'hi',
        user_id: 2,
        event_id: 1
      },
      2: {
        id: 2,
        body: 'bye',
        user_id: 1,
        event_id: 1
      }
    }
    join_groups: {
      1: {
        id: 1,
        group_id: 1,
        user_id: 1
      }
    },
    rsvps: {
      1: {
        id: 1,
        event_id: 5,
        user_id: 2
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