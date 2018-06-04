# Sample Home Page State

    {
        entities: {
            Projects: {
                1: {
                    id: 1,
                    img_url: "something/picturelocation",
                    user_id: 11,
                },
                2: {
                    id: 2,
                    img_url: "something2/picturelocation",
                    user_id: 11,
                }
            },
            likes: {
                1: {
                    id: 1,
                    project_id: 2,
                },
                2: {
                    id: 2,
                    project_id: 1,
                }
            },
            comments: {
                1: {
                    id: 1,
                    project_id: 2,
                },
                2: {
                    id: 2,
                    project_id: 1,
                }
            },
        },
        ui: {
            loading: true / false
        },
        session: { currentUserId: 25 }
    }