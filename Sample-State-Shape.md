```js
{
  entities: {
    users: {
      1: {
        id: ,
        username: '',
        email_address: '',
        profile_description: ''
        }
    },
    projects: {
      1: {
        id: 1,
        title: 'Project 1',
        description: 'a project that focuses on leather wallet',
        creator_id: 1,
        supporter_id: [1,2,3,4],
        category_id: 1,
        collection_id: 1,
        funding_goal: 1000,
        amount_pledged: 500,
        reward_offered: false,
        due_date: "May 25 2018",
        reward_id: [1,2,3]
      }  
    },
    categories: {
      1: {
        id: 1,
        name: "Education",
      }
    },
    collections: {
      1: {
        id: 1,
        name: "Potential Projects",
      }
    },
    pledges: {
      1: {
        id: 1,
        amount: 5000,
        supporter_id: 25,
        project_id: 2,
        reward_id: 10
      }
    },
    rewards: {
      1: {
        id: 1,
        project_id: 3,
        pledge_amount: 400,
        title: "$10 or more",
        item_name: ["Pistachio Wars sticker", "Newsletter"],
        description: "Won't let you down",
        estimated_delivery: "May 20 2018",
        delivery_location_limit: "Anywhere in the world",
        limited_availability: false,
        backer_limit: 500
      }
    },
    bookmarks: {
      1: {
        id: 1,
        watch_id: [1,2,3,4],
        project_id: [5,6,7],
      }
    },
    comments: {
      1: {
        id: 1,
        project_id: 1,
        commenter_id: 1,
      }
    }
  }
  ui: {
    loading: true/false,
    sorting: ['magic(random)', 'nearly funded', 'just launched', 'ending soon'],
  },
  errors: {
    login: ["Incorrect username/password combination"],
    projectRegistration: ["Required field"],
    signup: ["Required field"],
  }
}