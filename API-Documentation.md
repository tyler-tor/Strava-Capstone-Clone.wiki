## Home/Session
 - POST `/login` - Logs in a user
 - (if user not signed in) GET `/login` - Loads a login page for a user
 - (if signed in) GET `/` - Loads home/feed page for routes/workouts from user and friends
 - DELETE `/session` - Logs out a user
 - POST `/signup` - Creates a new user and redirects to home/feed page

## Users
 - GET `/users` - Loads all users that are available to add to friends list
 - GET `/users/:userId` - Loads information about a specified user

## Routes
 - GET `/routes` - loads all routes
 - GET `/routes/:routeId` - loads a specified route
 - POST `/routes` - creates a new route
 - PUT `/routes/:routeId` - update a specified route if they own the route
 - DELETE `/routes/:routeId` - delete a specified route if they own the route

## Workouts
 - GET `/workouts` - loads all workouts
 - GET `/workouts/:workoutId` - loads a specified workout
 - POST `/workouts` - creates a new workout
 - PUT `/workouts/:workoutId` - update a specified workout if they own the workout
 - DELETE `/workouts/:workoutId` - delete a specified workout if they own the workout

## Friends
 - GET `/friends` - loads all friends of current user
 - POST `/friends` - adds a user to friends list
 - DELETE `/friends/:userId` - removeds a user from friends list

## RouteComments
 - GET `/routes/:routeId/comments` - loads all comments from a specified route
 - POST `/routes/:routeId/comments` - creates a new comment for a specified route
 - PUT `/routeComments/:commentId` - updates a specified comment
 - DELETE `/routeComments/:commentId` - deletes a specified comment

## WorkoutComments
 - GET `/workouts/:workoutId/comments` - loads all comments from a specified workout
 - POST `/workouts/:workoutId/comments` - creates a new comment for a specified workout
 - PUT `/workoutComments/:commentId` - updates a specified comment
 - DELETE `/workoutComments/:commentId` - deletes a specified comment

