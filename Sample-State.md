
    entities: {
        sites: {
            1: {
                id: 1,
                host_id: 1,
                name: 'Yosemite 1'
                rv_allowed: false,
                pet_allowed: true,
                bike_activity: true,
                hike_activity: true,
                lat: 37.751428,
                long: -119.538031,
                state: 'CA',
                profile_photo_url: 'https://www.yosemite.com/wp-content/uploads/2016/04/Yosemite-Creek-Campground.png'
            },
            2: {
                id: 2,
                host_id: 2,
                name: 'SC 1',
                rv_allowed: true,
                pet_allowed: true,
                bike_activity: true,
                hike_activity: true,
                lat: 36.385839,
                long: -118.332244,
                state: 'CA',
                profile_photo_url: 'https://www.savetheredwoods.org/wp-content/uploads/Protect_SCMOG_large_Portola_PVescia8346.jpg'
            }
        },
        spots: {
            1: {
                id: 1,
                site_id: 1,
                host_id: 1,
                capacity: 4
            },
            2: {
                id: 2,
                site_id: 1,
                host_id: 1.
                capacity: 2
            },
            3: {
                id: 3,
                site_id: 2,
                host_id: 2,
                capacity: 2
            },
            4: {
                id: 4,
                site_id: 2,
                host_id: 2,
                capacity: 6
            }
        },
        users: {
            1: {
                id: 1,
                first_name: 'Ryan',
                last_name: 'Howard',
                email: 'r_dog@gmail.com',
                zip_code: 80231,
                state: 'CA'
            },
            2: {
                id: 2,
                first_name: 'Kyle',
                last_name: 'Jameson',
                email: 'kj@gmail.com',
                zip_code: 80222,
                state: 'CA'
            },
            3: {
                id: 3,
                first_name: 'Shai',
                last_name: 'Bruhis',
                email: 'sbru@gmail.com',
                zip_code: 94303,
                state: 'CA'
            },
            4: {
                id: 4,
                first_name: 'Diana',
                last_name: 'Wise',
                email: 'dwise@gmail.com',
                zip_code: 94304,
                state: 'CA'
            }
        },
        bookings: {
            1: {
                id: 1,
                user_id: 3,
                site_id: 2,
                spot_id: 4,
                group_size: 5,
                approved: true,
                reviewed: true
            },
            2: {
                id: 2,
                user_id: 4,
                site_id: 1,
                spot_id: 2,
                group_size: 1,
                approved: false,
                reviewed: false
            }
        },
        reviews: {
            1: {
                id: 1,
                user_id: 3,
                spot_id: 4,
                site_id: 2,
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
