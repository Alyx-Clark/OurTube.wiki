Sample State

```
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "email@email.com"
                username: "flames123",
                profileImage: "image.url",
            },
        },
        videos: {
            1: {
                id: 1,
                title: "Funny vid",
                description: "Watch this funny vid",
                uploaderId: 1,
                likes: 4,
                views: 8,
                uploadDate: 7 days ago,
                videoSRC: "video.file",
                thumbnailSRC: "pic.png",
                },
            },
         comments: {
            1: {
                id: 1,
                commenterId: 6,
                videoId: 5,
                body: 'this is a comment'
                },
            },
         videoLikes: {
            1: {
                id: 9,
                likerId: 5,
                videoId: 3
                },
            },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        session: ["Password too short"],
        login: ['Incorrect username/password'],
        comments: ['body cannot be blank'],
        videoUpload: ['Title cannot be blank']
    },
    session: { currentUserId: 3 }
}