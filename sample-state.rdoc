{
  entities: {
    stories: {
      1: {
        id: 1,
        title: "Dammy text",
        author_id: 11,
      },
      2: {
        id: 2,
        title: "Dammy text",
        author_id: 25
      },
      3: {
        id: 3,
        title: "Dammy text",
        author_id: 11
      }
    },
    claps: {
      1: {
        id: 1,
        story_id: 2,
        user_id: 11,
        num_of_claps: 6
      },
      2: {
        id: 2,
        story_id: 1,
        user_id: 11,
        num_of_claps: 2
      }
    },
    comments: {
      1: {
        id: 1,
        story_id: 2,
        user_id: 11
      },
      2: {
        id: 2,
        story_id: 1,
        user_id: 11
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        storyIds: [1, 3]
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      },
      25: {
        id: 25,
        username: "blue_toucan",
        storyIds: [2]
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}