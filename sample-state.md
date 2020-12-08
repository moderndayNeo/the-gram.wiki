```js
{
    entities: {  // relational (db) data goes here
        users: {
            1: {
                id: 1,
                name: 'Arnold',
                username: 'arnie85',
                email: 'arnie@example.com',
                bio: '5 time Mr Olympia',
                photo_url: '/activestorage/aws/828374833.jpg',
                post_ids: [1, 2, 3, 4],
                // follower_ids: [1, 3, 8, 11],
            },
            2: {
                id: 2,
                name: 'Franco',
                username: 'franco87',
                email: 'franco@example.com',
                bio: "A regular at Gold's Gym",
                photo_url: '/activestorage/aws/27494397483.jpg',
                post_ids: [5, 6, 7, 8],
                // follower_ids: [2, 3, 18, 22],
            },
        },
        posts: {
            1: {
                id: 1,
                author_id: 2,
                caption: 'Lovely sunny day',
                location: null,
                photo_url: '/activestorage/aws/273495.jpg',
                comment_ids: [1, 2, 4, 14],
                like_ids: [1, 2, 3, 4],
            },
            2: {
                id: 2,
                author_id: 4,
                caption: 'Lockdown is over!',
                location: null,
                photo_url: '/activestorage/aws/2874758.jpg',
                comment_ids: [3, 4, 5, 19],
                like_ids: [5, 6, 7, 8],
            },
        },
        comments: {
            1: {
                id: 1,
                author_id: 2,
                post_id: 4,
                parent_comment_id: null,
                content: 'All around me are familiar faces',
                like_ids: [1, 2, 3, 4],
            },
        },
        likes: {
            1: {
                liker_id: 3,
                likeabLe_id: 2,
            },
        },
    },
    session: { id: 2 }, // this is currentUser's id. Is null if not logged in
    errors: {
        session: [],
    },
    ui: {
        // ui-relevant state data goes here. No db data here
    },
}
```