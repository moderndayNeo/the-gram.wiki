```js
{
    entities: {
        users: {
            1: {
                id: 1,
                name: 'Arnold',
                username: 'arnie85',
                email: 'arnie@example.com',
                bio: '5 time Mr Olympia',
                photo_url: '/activestorage/aws/828374833.jpg',
                post_ids: [1, 2, 3, 4],
            },
            2: {
                id: 2,
                name: 'Franco',
                username: 'franco87',
                email: 'franco@example.com',
                bio: "A regular at Gold's Gym",
                photo_url: '/activestorage/aws/27494397483.jpg',
                post_ids: [5, 6, 7, 8],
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
                comment_ids: [9, 10, 11, 12],
            },
        },
        likes: {
            1: {
                id: 1,
                liker_id: 3,
                likeabLe_id: 2,
                likeable_type: 'post',
            },
        },
        follows: {
            1: {
                id: 1,
                follower_id: 1,
                followee_id: 2,
                followee_type: 'User',
            },
        },
        saves: {
            1: {
                id: 1,
                user_id: 1,
                post_id: 5,
            },
        },
        notifications: {
            1: {
                id: 1,
                notified_user_id: 2,
                notifiable_id: 3,
                notifiable_type: 'follow',
                message: 'followed you',
                read: false,
                source_user_id: 1,
                source_post_id: null,
                source_comment_id: null,
            },
        },
        hashtags: {
            1: {
                id: 1,
                tag_name: 'food',
            },
        },
        taggings: {
            1: {
                id: 1,
                post_id: 2,
                hashtag_id: 1,
            },
        },
    },
    session: {
        // current_user's info OR {} (not logged in)
        id: 2,
        name: 'Omar Little',
        username: 'omar',
        email: 'omar@example.com',
        bio: 'The Wire',
    },
    errors: {
        session: [],
        users: [],
        login: ['Incorrect username/password combination'],
    },
    ui: {
        // ui-relevant state data goes here. No db data here
        loading: true / false,
        modal: true / false,
    },
}
```