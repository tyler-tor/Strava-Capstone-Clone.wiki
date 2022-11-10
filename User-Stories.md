## Routes

### CREATE
- As a logged in user when I complete a route biking/running/hiking I would like to track my route that I just completed.

#### Acceptance Criteria: I should be able to...
- Click a button on the home/feed page that takes gives me a drop down of selections to add
 - With the route selection of Route it will send me to a 'create route' page
- Use a start point marker to set the point where I started my route
- Use a end point marker to set the point where I ended my route
- Will automatically generate a route from both points to save for my Route
- Choose the picture/video that I want to post with my route (optional)
- Know whenever the picture/video is done loading (uploading to S3)
- Enter in a Title for my route
- Enter a small description for my route
- Receive error messages if I type too many characters for my description
- Have the ability to cancel my creation of a route if I decide to back out
- Click a button that uploads my route when I'm done
- See my newly created Route on my profile page and home feed

### READ
- As a logged in user, I want to be able to see every user's routes.

#### Acceptance Criteria: I should be able to...
- Go to my home page/feed and see the routes from the people that I follow in chronological order
- Go to someone's profile page and see all of their routes in chronological order
- Go to my profile page and see all of my routes in chronological order
- Ability to view each individual Route start to finish points, images (if supplied), title and description
- Click on a route to see comments from other users on the route

### UPDATE
- As a logged in user, I want to update a route of mine so that I can correct any mistakes/adjustments I would like to make.

#### Acceptance Criteria: I should be able to...
- Click a button on the route to update the input fields as long as I own that route
- Change a routes start/end points, pictures, title and description
- Receive error messages if I type too many characters, don't set a start/end point, missing title
 - images and description will be optional input fields
- Click a button to cancel the edit if needed and take me back to the routes page
- Click a button that will update the specified route if completed
- See my updated route on the route page once the edit goes through

### DELETE
- As a logged in user, I want to be able to delete a route of mine.

#### Acceptance Criteria: I should be able to...
- Click a button on the route page that will pop up a confirmation message before completely deleting the route
- Cancel or confirm deletion
- See my route disappear off the page so that I know it's been deleted
- Never see the route on the site again

## Workouts

### CREATE
- As a logged in user when I complete a workout with the type biking/running(treadmill, no-location route)/strength I would like to track my route that I just completed.

#### Acceptance Criteria: I should be able to...
- Click a button on the home/feed page that give me a drop down selection to add
 - With the selection of 'Workout' it will send me to a 'create workout' form page
- Use a form to fill out the given fields to create a workout
- Choose the picture/video that I want to post with my workout (optional)
- Know whenever the picture/video is done loading (uploading to S3)
- Enter in a Title for my workout
- Enter a small description for my workout specifying what was done if other users would like for reference
- Have a specified amount of characters a user can type for description
- Have the ability to cancel my creation of a workout if I decide to back out
- Click a button that uploads my workout when I'm done
- See my newly created workout on my profile page and home feed

### READ
- As a logged in user, I want to be able to see every user's workouts.

#### Acceptance Criteria: I should be able to...
- Go to my home page/feed and see the workout from the people that I follow in chronological order
- Ability to see every users workout to explore other users and their profile page
- Go to someone's profile page and see all of their workouts in chronological order
- Go to my profile page and see all of my workouts in chronological order
- Ability to view each individual workout images (if supplied), title, description
- Click on a workout to see comments from other users on the workout

### UPDATE
- As a logged in user, I want to update a workout of mine so that I can correct any mistakes/adjustments I would like to make.

#### Acceptance Criteria: I should be able to...
- Click a button on the workout to allow me to modify the the input fields for the workout as long as I created that workout
- Change a workouts pictures, title and description
- Receive error messages if I type too many characters, don't set a required input field
 - images will be optional input fields
- Click a button to cancel the edit if needed and take me back to the workouts page
- Click a button that will update the specified workout if completed
- See my updated workout on the workouts page once the edit goes through

### DELETE
- As a logged in user, I want to be able to delete a workout of mine.

#### Acceptance Criteria: I should be able to...
- Click a button on the route page that will pop up a confirmation message before completely deleting the workout 
- Cancel or confirm deletion
- See my workout disappear off the page so that I know it's been deleted
- Never see the workout on the site again

## Friends

### Create
- As a user you can friend anyone using a button on a users profile page
#### Acceptance Criteria: I should be able to...
- By reaching a users profile page through the explore workout/route page you can visit a user via a link from a workout/route
- After clicking the 'Add Friend' button they will be added to your friends list

### READ
- As the user when scrolling through their profile/user feed they will be able to see workouts/routes of any Friends they have
#### Acceptance Criteria: I should be able to...
- You can view all friends from your profile/workout/route feed by their posted workout/route or by a friends list created

### UPDATE
- As a logged in user you can update your friend list by adding the viewed user from the 'Add Friend' button and will dynamically change to 'Unfriend' when they are already a friend by using this button it will update your friend list dynamically.

### DELETE
- As a logged in user, I want to be able to remove a user from my friend list.

## Comments

### Create
- As the user when scrolling through the feed you will be able to comment on individual workouts/routes
- Additionally you will be able to comment when a single workout/route is selected
#### Acceptance Criteria: I should be able to...
- Select a text area under a posted workout/route
- Type desired comment into selected field 
- Should not be able to create the comment if nothing was changed/type, will not be able to click submit "greyed out"
- Click a button to the right of the comment section 
- Choose the workout/route that I want to comment on
- Receive error messages if I type too many characters for my comment
- Click a button that uploads my comment when I'm done
- See my new comment after submitting on the given workout/route 

### READ
- You have to be logged in to see any comments on any posted workout/routes
#### Acceptance Criteria: I should be able to...
- Go to my home page/feed and see the posted workouts/routes with all comments associated with them
- Go to someone's posted workout/route and see all comments in chronological order
- See the comment with the username of the user that submitted the comment

### UPDATE
- As a logged in user, I want to update a comment of mine so that I can correct any mistakes I've made.
#### Acceptance Criteria: I should be able to...
- Should only see a ability to update a comment that belongs to the logged in user
- Should not be able to update the comment if nothing was changed/type, will not be able to click submit "greyed out"
- Receive error messages if I type too many characters
- Click a button to cancel the edit if needed and take me back to the posted workout/route
- Click a button that posts the update when I'm ready
- See my updated comment on the posted workout/route

### DELETE
- As a logged in user, I want to be able to delete a comment of mine.
- As well the owner of the posted workout/route can delete any comment on their post
#### Acceptance Criteria: I should be able to...
- Click a button on the post associated to the comment to delete the comment 
- Will only render a delete button if you are the owner of the comment or post

