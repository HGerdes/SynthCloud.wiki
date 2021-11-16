# Sign Up

***

* As an unregistered user, I want to be able to sign up for SynthCloud via a sign-up form.
  * When I'm on the /sign-up page:
    *Iwould like to be able to enter my email, username, and password on a sign-up form.
      *I would like the website to re-direct me upon successful completion of the sign-up form.
        *So that I can access the site's functionality
      * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

# Log In

* As a registered user, I want to be able to log in to SynthCloud via a log-in form.
  * When I'm on the /sign-in page:
    * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the signup form.
        * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

# Demo User

* As an unregistered and unauthorized user, I would like a clear and easy to find button on both the /signup and /login pages that allows me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

# Log out
* As a logged in user, I want to be able to easily log out through the navigation bar
    * I want to be able to log out on any page:
        * After logging out, I want to be redirected to the home page

# User-Stories
## Tracks
### Create 
* As a logged-in user, I want to be able to post my own tracks
  * When I'm on the /upload page:
    * I can submit a new track
      * So I can show off my musical talents
### Read
* As a logged-in / logged-out user, I want to be able to listen to tracks
  * When I'm on /main:
    * I can view recent uploads and search for tracks
      * So I can find something I like

### Delete
* As a logged-in user, I should be able to delete tracks that I upload
  * I should be able to click a delete button
    * The button will remove my track from the site


## Albums
### Read
* As a logged-in user, I want to be able to see tracks organized into albums.
  * When I'm on the `/albums/:id` page:
    * I can see album details 

### Create
* As a logged-in user, I want to be able to create an album.
  * When I'm on the `/album/create` page:
    * I can create an album with a name, description, and image
      * So that I can organize my tracks 
 
### Update
* As a logged-in user, I want to be able to edit the album I posted
  * When I'm on the `/album/:id` page
    * I can click an edit button and edit the name, description, and image
      * So that I can fix all my typos

### Delete
* As a logged-in user, I want to be able to delete the album I posted
  * When I'm on the `/album/:id` page:
    * I can click a delete button
      * Because my music is hot garbage

## Comments
### Read
* As a logged-in user, I want to be able to read comments.
  * When I'm on the `/tracks/:id` page:
    * I can read other people's comments
      * So that I can see what people think about my track or another user's track

### Create
* As a logged-in user, I want to be able to post a comment.
  * When I'm on the `/tracks/:id` page:
    * I can write a comment in the bottom of the page and submit it
      * So that I can share my thoughts on why the track is garbage and how I would do things better
 
### Update
* As a logged-in user, I want to be able to edit the comment that I posted.
  * When I'm on the `/tracks/:id` page:
    * I can find my comment and click an edit button
      * So that I can fix all my typos

### Delete
* As a logged-in user, I want to be able to delete the comment that I posted.
  * When I'm on the `/tracks/:id` page:
    * I can find my comment and click a delete button
      * Because I'm not nearly as smart as I thought I was