# Sample State

    {
        entities: {
            Projects: {
                1: {
                    id: 1,
                    img_url: "something1/picturelocation",
                    user_id: 11,
                },
                2: {
                    id: 2,
                    img_url: "something2/picturelocation",
                    user_id: 11,
                }
            },
            Users: {
                11: {
                    first_name: Barney,
                    last_name: Northrup,
                    img_url: "something/picturelocation",
                },
            },
            likes: {
                1: {
                    id: 1,
                    user_id: 11,
                    project_id: 2,
                },
                2: {
                    id: 2,
                    user_id: 11,
                    project_id: 1,
                }
            },
            comments: {
                1: {
                    id: 1,
                    user_id: 11,
                    project_id: 2,
                },
                2: {
                    id: 2,
                    user_id: 11,
                    project_id: 1,
                }
            },
        },
        ui: {
            loading: true / false
        },
        session: { currentUserId: 25 },
        errors: {
                 login: ["Incorrect username/password combination"],
                 projectForm: ["fill in missing information"]
        }
    }