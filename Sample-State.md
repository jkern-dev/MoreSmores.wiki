
    entities: {
        sites: {
            1: {
                id: 1,
                host_id: 1,
                name: 'Yosemite 1'
                rvAllowed: false,
                petAllowed: true,
                bikeActivity: true,
                hikeActivity: true,
                latitude: 37.751428,
                longitude: -119.538031,
                state: 'CA',
                profilePhotoUrl: 'https://www.yosemite.com/wp-content/uploads/2016/04/Yosemite-Creek-Campground.png'
            },
            2: {
                id: 2,
                hostId: 2,
                name: 'SC 1',
                rvAllowed: true,
                petAllowed: true,
                bikeActivity: true,
                hikeActivity: true,
                latitude: 36.385839,
                longitude: -118.332244,
                state: 'CA',
                profilePhotoUrl: 'https://www.savetheredwoods.org/wp-content/uploads/Protect_SCMOG_large_Portola_PVescia8346.jpg'
            }
        },
        users: {
            1: {
                id: 1,
                firstName: 'Ryan',
                lastName: 'Howard',
                email: 'r_dog@gmail.com',
                zipCode: 80231,
                state: 'CA'
            },
            2: {
                id: 2,
                firstName: 'Kyle',
                lastName: 'Jameson',
                email: 'kj@gmail.com',
                zipCode: 80222,
                state: 'CA'
            },
            3: {
                id: 3,
                firstName: 'Shai',
                lastName: 'Bruhis',
                email: 'sbru@gmail.com',
                zipCode: 94303,
                state: 'CA'
            },
            4: {
                id: 4,
                firstName: 'Diana',
                lastName: 'Wise',
                email: 'dwise@gmail.com',
                zipCode: 94304,
                state: 'CA'
            }
        },
        bookings: {
            1: {
                id: 1,
                userId: 3,
                siteId: 2,
                groupSize: 5,
                approved: true,
                reviewed: true
            },
            2: {
                id: 2,
                userId: 4,
                siteId: 1,
                groupSize: 1,
                approved: false,
                reviewed: false
            }
        },
        reviews: {
            1: {
                id: 1,
                userId: 3,
                siteId: 2,
                stars: 5,
                title: 'Great stay!',
                body: 'I had a great time at this site!'
            }
        }
    },
    ui: {
        loading: false
    },
    errors: {
        login: ['Incorrect credentials', 'Must be logged in'],
        review_content: ["Review title can't be blank", "Must provide star rating"]
    },
    session: { currentUser: 3 }
