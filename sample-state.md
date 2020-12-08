
***
```js
let state = {
    entities: {
        users: {
            1: {
                id: 1,
                name: 'Arnold',
                photo_url: '/activestorage/aws/828374833.jpg',
                follower_ids: [1, 3, 8, 11],
            },
            2: {
                id: 2,
                name: 'Franco',
                photo_url: '/activestorage/aws/27494397483.jpg',
                follower_ids: [2, 3, 18, 22],
            },
        },
        posts: {
            1: {
                id: 1,
                author_id: 2,
                photo_url: '/activestorage/aws/273495.jpg',
                description: 'Lovely sunny day',
                comment_ids: [1, 2, 4, 14],
            },
            2: {
                id: 2,
                author_id: 4,
                photo_url: '/activestorage/aws/2874758.jpg',
                description: 'Lockdown is over!',
                comment_ids: [3, 4, 5, 19],
            },
            comments: {},
        },
    },
    session: { id: "<current_users's id>" },
    errors: {
        session: [],
    },
    ui: {},
}
```
***


***
```js
let posts = {
    1: {
        id: 1,
        author_id: 3,
        caption: 'Back in the muay thai gym!',
        likes: {
            1: {
                id: 1,
                liker_id: 5
            },
            2: {
                id: 7,
                liker_id: 9
            }
        },
        comments: {
            1: {
                id: 1,
                author_id: 5,
                content: 'Dust them gloves off',
                comments: {
                    4: {
                        id: 4,
                        author_id: 3,
                        content: "It's been too long"
                    }
                },
                likes: {
                    1: {
                        id: 17,
                        liker_id: 32
                    },
                    2: {
                        id: 19,
                        liker_id: 12
                    }
                }
            },
            2: {
                id: 3,
                author_id: 7,
                content: 'Ahhh can\'t wait to get back!'
            }
        }
    },
    2: {

    }
}
```
***