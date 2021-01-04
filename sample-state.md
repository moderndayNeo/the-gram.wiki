```js
 {
    entities: {
        users: {
            1: {
                // current_user logged in
                id: 1,
                name: 'Arnold',
                username: 'arnie85',
                email: 'arnie@example.com',
                bio: '5 time Mr Olympia',
                photo_url: '/activestorage/aws/828374833.jpg',
                num_posts: 10,
                num_followers: 22,
                num_following: 12,
                follower_ids: [1, 2, 3, 4],
                followed_user_ids: [1, 2, 3, 4],
                liked_comment_ids: [1, 2, 3, 4],
                liked_post_ids: [1, 2, 3, 4],
                saved_post_ids: [1, 2, 3, 4],
            },
            2: {
                // normal user
                id: 2,
                name: 'Franco',
                username: 'franco87',
                email: 'franco@example.com',
                bio: "A regular at Gold's Gym",
                photo_url: '/activestorage/aws/27494397483.jpg',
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
                liker_ids: [1, 2, 3, 4],
                num_likes: 34,
            },
            2: {
                id: 2,
                author_id: 4,
                caption: 'Lockdown is over!',
                location: null,
                photo_url: '/activestorage/aws/2874758.jpg',
                comment_ids: [3, 4, 5, 19],
                liker_ids: [5, 6, 7, 8],
                num_likes: 34,
            },
        },
        comments: {
            1: {
                id: 1,
                author_id: 2,
                post_id: 4,
                parent_comment_id: null,
                body: 'There are no rainbows without rain',
                liker_ids: [1, 2, 3, 4],
                comment_ids: [9, 10, 11, 12],
                num_likes: 34,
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
    },
    session: {
        // current_user's ID or null if not logged in
        id: 1,
    },
    errors: {
        session: ['Incorrect username/password combination'],
        users: [],
    },
    ui: {
        postModal: null,
        commentModal: null,
        clipboardPopup: false,
        dmModal: false,
        editProfilePopup: false,
        passwordPopup: false,
    },
    upload: {
        originalImage: null,
        editedImage: null,
        pageType: 'edit',
        imageFor: null,
        adjustments: {
            filter: 'Normal',
            rotation: 0,
            fitWidth: false,
        },
        postSubmissionReceived: false,
        uploading: false,
    },
}
```