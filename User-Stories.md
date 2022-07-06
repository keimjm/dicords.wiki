## A. Replace default README File
**User Story**
> •	As an Uninvolved Developer, I want to be able to access completed Readme file so that I can understand more about this project. 

### Acceptance Criteria
> •	Readme located at the root of the project has been updated with info from the wiki.   
<br>
<br>
<br>

## B. Replace default favicon File
**User Story**
> •	As a User, I want to see an updated favicon so that I can easily identify the application in a list of tabs. 

### Acceptance Criteria
> •	Favicon has been updated from the default icon provided by the project starter.
<br>
<br>
<br>

## C. Deploy for the first time
**User Story**
> •	As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently.
 
### Acceptance Criteria
> •	The cloned starter app has been deployed to Heroku.
<br>
<br>
<br>

## D. Splash Page
**User Story**
> •	As a user, I want to quickly learn/be reminded what the site is about, and be feel enthusiastic about using it, and have a convenient area to access or any related functionality.

### Acceptance Criteria
> •	There should be a content section that explains/shows/illustrates what the site is about <br>
> •	There should be stylistic content that complements with the why/purpose and attitude of the site <br>
> •	There should be links that allow easy access and navigation into the site<br><br>
<br>
<br>
<br>

## E. Users

### E1. Sign up // Authorize User
**User Story**
> •	As an unregistered and unauthorized user, I want to be able to register for authorized user access to the site... so that I can make content purchases, store purchases in an online library, and upload my own homebrew content for sale.

### Acceptance Criteria:
> •	There should be a nav link to a page or module containing a sign-up form <br>
> •	The sign-up form should clearly indicate what information is required of the user <br>
> •	If the sign-up form is submitted with invalid data, the form should re-render with error messages <br>
> •	If sign-up form is submitted correctly, the user should be redirected to the site home page <br><br>

### E2. Log in // Authenticate User
**User Story**
> •	As a registered and unauthorized user, I want to be able to login for authorized user access to the site... so that I can chat with friends and join servers/channels 

### Acceptance Criteria
> •	There should be a nav link to a page or module containing a login form <br>
> •	The login form should clearly indicate what information is required of the user <br>
> •	If the login form is submitted with invalid data, the form should re-render with error messages <br>
> •	If the login form is submitted correctly, the user should be redirected to the site home page <br><br>

### E4. Error Handling
**User Story**
> •	As a Developer, I want to validate the Login/Signup forms being submitted so my users can consistently access the site, have access to their resources, and have their resources be protected. 

### Acceptance Criteria
> •	Log In: Catch, generate and display error if the username/password combination is wrong, or the user does not exist the login fails. <br>
> •	Log In: Catch, generate and display errors to the end user if fields are invalid. <br>
> •	Sign Up: Catch, generate and display error if if the username/email already exists.<br>
> •	Sign Up: Catch, generate and display errors to the end user if fields are invalid.  <br><br>


### E5. Logout Functionality**
**User Story**
> •	As a logged-in User, I can log out of my account so I can ensure it isn’t used without my permission. 

### Acceptance Criteria
> •	A link/button appears in the navigation for Log Out (only when logged in)<br>
> •	When clicking this button/link the session ends and the user is logged out<br>
> •	When refreshing the page or traveling to other pages the user does not appear to be logged in <br>
> •	The logged out user can log in with a separate account without issue. <br><br>
<br>
<br>
<br>

## F. Chat 

### F1. Read - Collective
**User Story**
•	As a user, I am able to navigate to a page that displays my messages with friends and be able to respond/chat with them

### Acceptance Criteria
> •	There should be a nav link on the side to this general content display page<br>
> •	The list of messages should be easy to tell apart and click on to see the conversation<br>

### F2. Read - Single
**User Story**
> •	As a user, I am able to navigate to a page that displays the details of a particular conversation between friends

### Acceptance Criteria
> •	Whenever messages are listed, I am able to click on an attached link to access its particular conversation<br>

### F3. Create
**User Story**
> •	As a logged in user, I can create a new message by clicking on a list of friends and creating a new conversation
 
### Acceptance Criteria
> •	There should be a list of friends in the nav bar that takes the user to a new conversation<br>

### F4. Update
**User Story**
> •	As a logged in user, I can edit a message that I sent in a conversation

### Acceptance Criteria
> •	There must be a button that allows only the owner of a message to edit it<br>

### F5. Brew (Content) Posts/Listings Tags
**User Story**
•	As a user, I am able to use descriptive tags to search categories of brew postings, and to label my own brew posting uploads... so that I can conveniently peruse relevant material and enable others to do the same.

### Acceptance Criteria
> •	There should be dropdown tag menu in the brew upload form.<br>
> •	Content on the main page is recommended through tag.<br>
> •	Search can use tags<br><br>
<br>
<br>
<br>


## G. Servers/Channels

### G1. Read
**User Story**
> •	As a user, when I navigate to a particular Server. I also can see all of the Servers I am a part of/own. Within each Server I can see the Channels within that Server

### Acceptance Criteria
> •	The list of servers should be grouped together on the particular/singular Post/Listing page, as well as easy to read and distinguish from one another<br>
	
### G2. Create
**User Story**
> •	As a logged in user, I can create a Server as well as create a Channel within that Server

### Acceptance Criteria:
> •	There should be a button to allow a user to create a new Server/ create a new channel within that server<br>

### G3. Update
**User Story**
> •	As a logged-in user, I can edit my own Server and Channel

### Acceptance Criteria:
> •	There must be input values in order to submit the edit request<br>
> •	There must be a button that allows only the owner of a server/channel to edit it<br>

### G4. Delete
**User Story**
> •	As a logged in user, I can delete my own server/ channel

### Acceptance Criteria:
> •	Should only be able to delete the server/channel if the logged in user owns it. <br>
> •	Display a confirmation before deleting a server/channel with a cancel button <br>
<br>
<br>
<br>

