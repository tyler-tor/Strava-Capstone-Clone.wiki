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
- Click a button on the post's page to take me to a form that has the existing caption there for me to edit
- Change a routes start/end points, pictures, title and description
- Receive error messages if I type too many characters, don't set a start/end point, missing title
 - images and description will be optional input fields
- Click a button to cancel the edit if needed and take me back to the routes page
- Click a button that will update the specified route if completed
- See my updated route on the route page once the edit goes through

### DELETE
- As a logged in user, I want to be able to delete a route of mine.

#### Acceptance Criteria: I should be able to...
- Click a button on the route page that will pop up a confirmation message before completely deleting the post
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
- Go to my home page/feed and see the routes from the people that I follow in chronological order
- Go to someone's profile page and see all of their routes in chronological order
- Go to my profile page and see all of my routes in chronological order
- Ability to view each individual Route start to finish points, images (if supplied), title and description
- Click on a route to see comments from other users on the route

### UPDATE
- As a logged in user, I want to update a route of mine so that I can correct any mistakes/adjustments I would like to make.

#### Acceptance Criteria: I should be able to...
- Click a button on the post's page to take me to a form that has the existing caption there for me to edit
- Change a routes start/end points, pictures, title and description
- Receive error messages if I type too many characters, don't set a start/end point, missing title
 - images and description will be optional input fields
- Click a button to cancel the edit if needed and take me back to the routes page
- Click a button that will update the specified route if completed
- See my updated route on the route page once the edit goes through

### DELETE
- As a logged in user, I want to be able to delete a route of mine.

#### Acceptance Criteria: I should be able to...
- Click a button on the route page that will pop up a confirmation message before completely deleting the post
- Cancel or confirm deletion
- See my route disappear off the page so that I know it's been deleted
- Never see the route on the site again

## 2. Comments

### Create
- As the user when scrolling through the feed you will be able to comment on individual posts 
- Additionally you will be able to comment when a single post is selected
#### Acceptance Criteria: I should be able to...
- Select a text area under a post
- Type desired comment into selected field 
- Should not be able to create the comment if nothing was changed/type, will not be able to click submit "greyed out"
- Click a button to the right of the comment section 
- Choose the picture/video that I want to comment on
- Receive error messages if I type too many characters for my comment
- Click a button that uploads my comment when I'm done
- See my new comment after submitting on the given image

### READ
- You have to be logged in to see any comments on any posts
#### Acceptance Criteria: I should be able to...
- Go to my home page/feed and see the posts with all comments associated with them
- Go to someone's post and see all comments in chronological order
- See the comment with the username of the user that submitted the comment

### UPDATE
- As a logged in user, I want to update a post of mine so that I can correct any mistakes I've made.
#### Acceptance Criteria: I should be able to...
- Should only see a ability to update a comment that belongs to the logged in user
- Should not be able to update the comment if nothing was changed/type, will not be able to click submit "greyed out"
- Receive error messages if I type too many characters
- Click a button to cancel the edit if needed and take me back to the post page/home feed
- Click a button that posts the update when I'm ready
- See my updated post on the post page once the edit goes through

### DELETE
- As a logged in user, I want to be able to delete a post of mine.
- As well the owner of the post can delete any comment on their post
#### Acceptance Criteria: I should be able to...
- Click a button on the post associated to the comment to delete the comment 
- Will only render a delete button if you are the owner of the comment or post

## 4. Followers

### Create
- Through the explore page, comments, or likes on other's posts, visit a new user's profile and click the follow button.
- After hitting follow button, button transforms into following icon.

### Read
- On any profile, click on the followers or following to display all associated users.

### Delete
- The user can click the following button.
- Clicking the button will render a modal to confirm your decision (unfollow, cancel).
- Selecting unfollow will revert the original following button back to the unfollow state.
- Cancel will close the modal

