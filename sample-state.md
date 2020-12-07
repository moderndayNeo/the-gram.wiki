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