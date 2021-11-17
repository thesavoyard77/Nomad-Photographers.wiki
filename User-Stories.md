**User Story**
### As a user I want to create an account so I can access all the websites features

**Acceptance Criteria**
- [ ] While not logged in, a link will appear to sign up.
- [ ] When clicking the button the user should either be redirected to the sign up form or it should pop up as a modal
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to their own travel page where their photos will be displayed
- [ ] The user has some indication that the user is now logged in. 

As a User, I want to login with my previously created account so I can use the website. 

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 


### As a user I want to upload or link photos so that me and my followers can see where I've been

**Acceptance Criteria**
- [ ] If I am logged in, on my page I will see a link or a button to add photos
- [ ] I will either be redirected to the form or it will pop up as a modal
- [ ] I will either be asked to provide a link or upload from my local machine (bonus feature)
- [ ] I will be asked to select the closest major city where the photo was taken (auto-fill search, drop down, or map depending on constraints)
- [ ] (bonus) I can select the exact location the photo was taken in on a map
- [ ] I can enter a brief description with the photo
- [ ] When I press the submit button either the modal will close or I will be redirected back to my page where my photo will be on my most recent photos
- [ ] If I leave a field blank I want an error telling me what fields are required

### As a user I want to browse other's photos by location and interact with the photos

**Acceptance Criteria**
- [ ] When I navigate to a city either through search or link I want to see user photos of that city
- [ ] I want to like photos that I find interesting
- [ ] I want to comment on photos that I find interesting
- [ ] I want to follow other users that I know or that have interesting photos

### As a user I want to be able to navigate to user's pages, see where they've been, see their photos, and follow that user

**Acceptance Criteria**
- [ ] On a users page I want a follow button, when I click it I want it to tell me that I am following that user
- [ ] If I choose to unfollow a user, I should click the following button and it should switch to follow
- [ ] The user's photos should be sorted by most popular in one carousel and by city below that (possibly model links to expand each city)
- [ ] The user's photos should have the same functionality as by location, I should be able to like and comment on the photo

***Error handling Complete***
**User Story**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 

**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 
 