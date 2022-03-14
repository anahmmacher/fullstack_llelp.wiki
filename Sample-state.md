```js
{
    entities: {
        users: {
            1: {
              
                id: 1,
                first_name: "Karen",
                last_name: "Smith",
                email: "asymmetrial_bob@gmail.com",
                review_ids: [1, 2]
            },
            2: {
                id: 2,
                first_name: "Al",
                last_name: "Beebach",
                email: "not_a_robot@gmail.com",
                review_ids: [3]
            },
            3: {
                id: 3,
                first_name: "Ann",
                last_name: "Hiro",
                email: "so_brave@email.com",
		    review_ids: [4, 5]
            },
        },
        businesses: {
            1: {
                id: 1,
                name: "Pizzarriba",
                category: "Restaurant",
                address: "123 fake St",
                city: "San Jose",
                state: "CA",
                zip_code: 00000,
                phone_number: 0123456789,
                website: "www.pizzarriba.com",
                review_ids: [1, 3, 4]
            },
            2: {
                id: 2,
                name: "Sneed's Feed and Seed",
                category: "Gardening",
                address: "222 3rd St",
                city: "San Jose",
                state: "CA",
                zip_code: 00000,
                phone_number: 9876543210,
                website: "www.formerlychucks.com",
                review_ids: [2, 5]
            }
        },
        reviews: {
            1: {
                id: 1,
                user_id: 1,
                business_id: 1,
                body: "I saw a mouse run in and out of the kitchen multiple times.",
                rating: 1
            },
            2: {
                id: 2,
                user_id: 1,
                business_id: 2,
                body: "Go-to place for all agricultural needs.",
                rating: 4
            },
            3: {
                id: 3,
                user_id: 2,
                business_id: 1,
                body: "Pizza is good and the service is fast.",
                rating: 4
            },
            4: {
                id: 4,
                user_id: 3,
                business_id: 1,
                body: "Would come back again.",
                rating: 4
            },
            5: {
                id: 5,
                user_id: 3,
                business_id: 2,
                body: "I liked it better before the new managment took over.",
                rating: 1
            }
        },
        ui: {
            loading: true / false
        },
        errors: {
            login: ["Incorrect username/password"],
                   review: ["Rating can't be blank", "Message can't be blank"] 
        },
        session: { 
            currentUserId: 1 
        }
    }
}