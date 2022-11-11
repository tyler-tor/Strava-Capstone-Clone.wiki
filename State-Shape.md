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
>* friends: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* routeComments: { commentId: { userId: int , username: string, body: string, routeId: int }, commentId: { userId: int,  username: string, body : string, routeId: int }, commentId: { userId: int, username: string, body: string, routeId: int } }
>* workoutComments: { commentId: { userId: int , username: string, body: string, workoutId: int }, commentId: { userId: int,  username: string, body : string, workoutId: int }, commentId: { userId: int, username: string, body: string, workoutId: int } }
* }

# Clicking on a route/workout in a profile

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}}
>* routes: { routeId: { image: url, title: string, description: string, startPoint: coordinate, endPoint: coordinate, distance: int, time: timestamp }}
>* workouts: { workoutId: { image: url, title: string, description: string, type: string, time: timestamp }}
>* users: {userId: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}, userId: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}}
>* friends: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* routeComments: { commentId: { userId: int , username: string, body: string, routeId: int }, commentId: { userId: int,  username: string, body : string, routeId: int }, commentId: { userId: int, username: string, body: string, routeId: int } }
>* workoutComments: { commentId: { userId: int , username: string, body: string, workoutId: int }, commentId: { userId: int,  username: string, body : string, workoutId: int }, commentId: { userId: int, username: string, body: string, workoutId: int } }
* }

# Clicking on a username for profile

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}}
>* routes: { routeId: { image: url, title: string, description: string, startPoint: coordinate, endPoint: coordinate, distance: int, time: timestamp }}
>* workouts: { workoutId: { image: url, title: string, description: string, type: string, time: timestamp }}
>* users: {userId: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}, userId: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}}
>* friends: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* routeComments: { commentId: { userId: int , username: string, body: string, routeId: int }, commentId: { userId: int,  username: string, body : string, routeId: int }, commentId: { userId: int, username: string, body: string, routeId: int } }
>* workoutComments: { commentId: { userId: int , username: string, body: string, workoutId: int }, commentId: { userId: int,  username: string, body : string, workoutId: int }, commentId: { userId: int, username: string, body: string, workoutId: int } }
>* currentProfile: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}}
* }


# Clicking on a comments for route/workout

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}}
>* routes: { routeId: { image: url, title: string, description: string, startPoint: coordinate, endPoint: coordinate, distance: int, time: timestamp }}
>* workouts: { workoutId: { image: url, title: string, description: string, type: string, time: timestamp }}
>* users: {userId: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}, userId: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}}
>* friends: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* routeComments: { commentId: { userId: int , username: string, body: string, routeId: int }, commentId: { userId: int,  username: string, body : string, routeId: int }, commentId: { userId: int, username: string, body: string, routeId: int } }
>* workoutComments: { commentId: { userId: int , username: string, body: string, workoutId: int }, commentId: { userId: int,  username: string, body : string, workoutId: int }, commentId: { userId: int, username: string, body: string, workoutId: int } }
* }

# Clicking to view all users followers/following

* state: {
>* session: { user: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}}
>* routes: {}
>* workouts: {}
>* users: {userId: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}, userId: {userId: int, username: string, profilePicture: string, firstName: string, lastName: string, createdAt: timestamp}}
>* friends: {userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}, userId: {userId: int, username: string, profilePicture: string}}
>* routeComments: { commentId: { userId: int , username: string, body: string, routeId: int }, commentId: { userId: int,  username: string, body : string, routeId: int }, commentId: { userId: int, username: string, body: string, routeId: int } }
>* workoutComments: { commentId: { userId: int , username: string, body: string, workoutId: int }, commentId: { userId: int,  username: string, body : string, workoutId: int }, commentId: { userId: int, username: string, body: string, workoutId: int } }
* }