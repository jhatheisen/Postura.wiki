``` js
store = {
  session: {
    user: {
      email: 'demo@aa.io',
      id: 1,
      username: 'Demo'
    }
  },

  projects: {
    projects: [
      {
        id: 1,
        owner_id: 1,
        name: 'Website',
        description: 'przzzzzzzz',
        due_date: 'Mon, 05 Feb 2024 00:00:00 GMT',
      },
      {
        id: 2,
        owner_id: 2,
        name: 'Website',
        description: 'przzzzzzzz',
        due_date: 'Mon, 05 Feb 2024 00:00:00 GMT',
      },
    ],

    projectDetails: {
      description: 'przzzzzzzz',
      due_date: 'Mon, 05 Feb 2024 00:00:00 GMT',
      id: 1,
      name: 'Website',
      owner: {
        email: 'demo@aa.io',
        id: 1,
        username: 'Demo'
      },
      users: [
        {
          email: 'demo@aa.io',
          id: 1,
          username: 'Demo'
        },
        {
          id: 2,
          username: 'marnie',
          email: 'marnie@aa.io',
        }
      ]
    }
  },

  tasks: {
    projectTasks: [
      {
        creation_date: 'Thu, 02 Mar 2023 00:00:00 GMT',
        description: null,
        due_date: 'Thu, 02 Mar 2023 00:00:00 GMT',
        id: 16,
        name: 'zzzzzz',
        project_id: 1,
        users: [
          {
            id: 2,
            username: 'marnie',
            email: 'marnie@aa.io',
          }
        ]
      }
    ]
  }
}
```