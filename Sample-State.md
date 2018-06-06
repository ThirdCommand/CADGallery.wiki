# Sample State

    {
        entities: {
            projects: {
                1: {
                    id: 1,
                    imgUrl: "something1/picturelocation",
                    likeCount: 1,
                    userId: 11,
                },
                2: {
                    id: 2,
                    imgUrl: "something2/picturelocation",
                    likeCount: 1,
                    userId: 11,
                }
            },
            users: {
                11: {
                    firstName: Barney,
                    lastName: Northrup,
                    imgUrl: "something/picturelocation",
                },
            },
            likes: {
                1: {
                    id: 1,
                    userId: 11,
                    projectId: 2,
                },
                2: {
                    id: 2,
                    userId: 11,
                    projectId: 1,
                }
            },
            comments: {
                1: {
                    id: 1,
                    userId: 11,
                    projectId: 2,
                },
                2: {
                    id: 2,
                    userId: 11,
                    projectId: 1,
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