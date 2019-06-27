`{`
  `entities: {`
    `tasks: {`
      `1: {`
        `id: 1,`
        `description: "Need help with cleaning both bathrooms. Make sure to scrub the bathtub!"`
        `category_id: 1,`
        `user_id: 17,`
        `tasker_id: 4,`
        `location: "825 Battery St., San Francisco, CA, 94111",`
        `vehicle_required: false,`
        `completed: false`
      `},`
      `2: {`
        `id: 2,`
        `description: "Need to move 45-50 boxes filled with merchandise. "`
        `category_id: 4,`
        `user_id: 19,`
        `tasker_id: 5,`
        `location: "505 Sansome St., San Francisco, CA, 94111",`
        `vehicle_required: true,`
        `completed: false`
      `}`
    `},`
    `users: {`
      `19: {`
        `id: 19,`
        `email: "ddrogba@gmail.com",`
        `first_name: "Didier",`
        `last_name: "Drogba",`
        `zip_code: 94111,`
        `is_rabbit: false,`
        `hourly_rate: null,`
        `has_vehicle: false,`
        `tasker_description: null,`
        `user_task_ids: [2],`
        `tasker_task_ids: []`
      `},`
      `5: {`
        `id: 5,`
        `email: "cunder@asroma.com",`
        `first_name: "Cengiz",`
        `last_name: "Under",`
        `zip_code: 94598,`
        `is_rabbit: false,`
        `hourly_rate: 50,`
        `has_vehicle: true,`
        `tasker_description: "I have 10 years of experience in moving stuff.",`
        `user_task_ids: [],`
        `tasker_task_ids: [2]`
      `}`
    `},`
    `categories: {`
      `1: {`
        `id: 1,`
        `name: "Cleaning"`
      `},`
      `4: {`
        `id: 4,`
        `name: "Moving"`
      `}`
    `}`
  `},`
  `ui: {`
    `loading: true/false`
  `},`
  `errors: {`
    `login: ["Incorrect username/password combination"],`
  `},`
  `session: {`
    `currentUser: {`
      `id: 19,`
      `first_name: "Didier",`
      `last_name: "Drogba",`
      `email: "ddrogba@gmail.com",`
      `task_ids: [2]`
    `}`
  `}`
`}`