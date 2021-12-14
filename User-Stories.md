# Project Manager
### Replace default README file
**User Story**
- [ ] As a Project Manager, I want to see a completed README file so that I can understand more about the project.

**Acceptance Criteria**
- [ ] Readme located at the root of the project has been updated with info from the wiki.
***

### Replace default favicon file
**User Story**
- [ ] As a Project Manager, I want to see an updated favicon so that I can easily identify the application in a list of tabs.

**Acceptance Criteria**
- [ ] Favicon has been updated from the default icon provided by the project starter.
***

### Demo Login Functionality Complete
**User Story**
- [ ] As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  

**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.
***

# Developer
### Deploy for the first time
**User Story**
- [ ] As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently.

**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku.
***

### Create About Links on the Home Page
**User Story**
- [ ] As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project.

**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of the application.
***

### Error handing Complete
**User Story**
- [ ] As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 

**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 
***

# User
### Sign Up Functionality
**User Story**
- [ ] As a User, I want to create an account so I can use the website. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in. 
***

### Login Functionality
**User Story**
- [ ] As a User, I want to login with my previously created account so I can use the website. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 
***

### Login Functionality Complete
**User Story**
- [ ] As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 
***

### Auth Styling Complete
**User Story**
- [ ] As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided

**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately. 
***

# Posts
### Creating a Post
**User Story**
- [ ] As a User, I want to create posts to express my thoughts

**Acceptance Criteria**
- [ ] There is a textbox in the home/profile page that allows the User to enter their comment.
- [ ] There is a button to submit the post.
- [ ] The post is displayed underneath the textbox.
***

### Reading Posts
**User Story**
- [ ] As a User, I want to be able to see all the posts so I know what other people are thinking.

**Acceptance Criteria**
- [ ] When a user is logged in, they will be able to see posts on the home/profile page.
- [ ] Users will only be able to see posts made by them or their friends.
***

### Updating Posts
**User Story**
- [ ] As a Logged In User, I want to be able to edit my posts in case I ever change my mind. 

**Acceptance Criteria**
- [ ] A User is able to click on an edit button on a post that they made.
- [ ] After a successful edit, the page re-renders and the updated post is displayed.
***

### Deleting Post
**User Story**
- [ ] As a Logged In User, I want to be able to delete my posts so no one can see them anymore. 

**Acceptance Criteria**
- [ ] A User is able to go to any of their posts and click on a button to delete it.
- [ ] A confirmation modal will appear to protect the User from accidentally deleting a post.
- [ ] After a post is deleted, the page will re-render without the deleted post.
***

# Comments
### Creating a Comment
**User Story**
- [ ] As a User, I want to create comments to express my thoughts

**Acceptance Criteria**
- [ ] There is a textbox under each post that allows the User to enter their comment.
- [ ] There is a button to submit the comment.
- [ ] The comment is displayed underneath the post.
***

### Reading Comments
**User Story**
- [ ] As a User, I want to be able to see all the comments so I know what other people are thinking.

**Acceptance Criteria**
- [ ] When a user is logged in, they will be able to see comments on each post.
- [ ] Users will only be able to see comments in the posts that are created by them or their friends.
***

### Updating Comments
**User Story**
- [ ] As a Logged In User, I want to be able to edit my comments in case I ever change my mind. 

**Acceptance Criteria**
- [ ] A User is able to click on an edit button on a comment that they made.
- [ ] After a successful edit, the page re-renders and the updated comment is displayed.
***

### Deleting Comments
**User Story**
- [ ] As a Logged In User, I want to be able to delete my comments so no one can see them anymore. 

**Acceptance Criteria**
- [ ] A User is able to go to any of their comments and click on a button to delete it.
- [ ] A confirmation modal will appear to protect the User from accidentally deleting a comment.
- [ ] After a comment is deleted, the page will re-render without the deleted comment.
***

# Photos
### Creating a Photo
**User Story**
- [ ] As a User, I want to create photos so all my friends can see them.

**Acceptance Criteria**
- [ ] There is a button in your profile page that allows the User to add a photo.
***

### Reading Photo
**User Story**
- [ ] As a User, I want to be able to see all the photos so I can see stay connected with my friends.

**Acceptance Criteria**
- [ ] When a User is logged in, they can see the photos on the side of each User's profile.
- [ ] A User can click on the photos tab in on their profile page to see all the profiles they have uploaded.
***

### Deleting Photos
**User Story**
- [ ] As a Logged In User, I want to be able to delete my photos so no one can see them anymore. 

**Acceptance Criteria**
- [ ] A User is able to go to any of their photos and click on a button to delete it.
- [ ] A confirmation modal will appear to protect the User from accidentally deleting a photo.
- [ ] After a photo is deleted, the page will re-render without the deleted photo.
***
