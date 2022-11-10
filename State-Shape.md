# Project Planning State Shape

# Slices of State

## Home Page, non logged in user
* state: {
>* session: {}
>* routes: {}
>* routeComments: {}
>* workoutComments: {}
>* users: {}
>* friends: {}
>* workouts: {}
* }

## After Logging In
* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* routes: { routeId: { image: url, title: string, description: string, startPoint: coordinateSet, endPoint: coordinateSet, distance: int, time: timestamp, userId: int }, routeId: { image: url, title: string, description: string, startPoint: coordinateSet, endPoint: coordinateSet, distance: int, time: timestamp, userId: int }}
>* workouts: { workoutId: { image: url, title: string, description: string, type: string, distance: int, time: timestamp, userId: int }, workoutId: { image: url, title: string, description: string, type: string, distance: int, time: timestamp, userId: int }
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* routeComments: { commentId: { userId: int , username: string, body: string, routeId: int }, commentId: { userId: int,  username: string, body : string, routeId: int }, commentId: { userId: int, username: string, body: string, routeId: int } }
>* workoutComments: { commentId: { userId: int , username: string, body: string, workoutId: int }, commentId: { userId: int,  username: string, body : string, workoutId: int }, commentId: { userId: int, username: string, body: string, workoutId: int } }
* }

-------------------------------------------------------------------------------------------------------------------------------------------------------
# Clicking on a post in a profile

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }}
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: { commentId: { userId: int , username: string, body: string }, commentId: { userId: int,  username: string, body : string }, commentId: { userId: int, username: string, body: string } }
* }

# Clicking on a username for profile

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }, postId: { image: url, caption: string, likes: int }, postId: { image: url, caption: string, likes: int } }
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: { commentId: { userId: int , username: string, body: string }, commentId: { userId: int,  username: string, body : string }, commentId: { userId: int, username: string, body: string } }
>* currentProfile: { user: {userId: int, username: string, profilePicture: string}}
* }

# Clicking on likes for post to view all likes

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }}
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: {}
* }

# Clicking on a comments for post

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: { postId: { image: url, caption: string, likes: int }}
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: { commentId: { userId: int , username: string, body: string }, commentId: { userId: int,  username: string, body : string }, commentId: { userId: int, username: string, body: string } }
* }

# Clicking to view all users followers/following

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string}}
>* posts: {}
>* users: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* comments: {}
* }