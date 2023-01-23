# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a login form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

## Project Instructions

### Create Project Instructions

* As a logged in user, I want to be able to share instructions on how to do something.
  * When I'm on the `/editor` page:
    * I can fill in details like supplies necessary and steps to complete a project.
      * So that I can share a full instruction sheet on how to do something.

### Viewing Project Instructions

* As a logged in _or_ logged out user, I want to be able to view a selection of project instructions based on category.
  * When I'm on the `/` page:
    * I can view the five most recently posted instructions for the 7 different categories.
      * So that I can peruse a few different project ideas and instructions and find something interesting if I don't have a specific project in mind.

* As a logged in _or_ logged out user, I want to be able to view instructions for a specific project and its associated Comments.
  * When I'm on the `/projects/:id` page:
    * I can view the content of the Project Instructions, as well as the associated Comments.
      * So that I can read and follow the details of the instructions to complete the project on my own and interact by reading or leaving my own comment.

### Updating Project Instructions

* As a logged in user, I want to be able to edit my Project Instructions by clicking an Edit button associated with the Project's Instructions.
  * When I'm on the `/projects/:id` page:
    * I can click "Edit" to make permanent changes to the Project Instructions I have posted.
      * So that I can fix any errors I make in my instructions.

### Deleting Project Instructions

* As a logged in user, I want to be able to delete my Project Instructions by clicking a Delete button associated with the Project Instructions on its edit page.
  * When I'm on the `/editor/:id` page:
    * I can click "Unpublish" to permanently delete a project instruction page I have posted.
      * So that when I no longer want to share those instructions with others, I can easily remove it.

## Project Step Images

### Creating Images for each step in my Project Instructions

* As a logged in user, I want to be able to add images to some of my directional steps to help readers better understand how to follow the steps.
  * When I'm on the `/editor` or `/editor/:id` page:
    * I can add a url to an image for each step in my project instructions.
      * So that the images will appear under those steps in that project's instructions page.

### Viewing Images for each step in a project instruction page

* As a logged in _or_ logged out user, I want to be able to see corresponding images for a step in a project's instruction page.
  * When I'm on the `/projects/:id` page:
    * I can scroll through each step in the instructions and see pictures associated with the step the image is for.
      * So that I can get a better idea of what each step should ideally look like.

### Updating Images for each step in a project instruction page

* As a logged in user, I want to be able to change already uploaded images to some of my directional steps
  * When I'm on the `/editor/:id` page:
    * I can change an already uploaded image to a different one.
      * So that if I'd uploaded the wrong image or made a new one with better details, I can have that on the instruction page instead.

### Deleting Images for each step in a project instruction page

* As a logged in user, I want to be able to delete an already uploaded image from a step
  * When I'm on the `/editor/:id` page:
    * I can click "Delete" to remove an already uploaded image.
      * So that that image doesn't appear on that project instruction page if it no longer works for that step and I do not have another to share.

## Comments on a Project Instruction Page

### Creating a comment on a project instruction page

* As a logged in user, I want to be able to leave a comment on a project instruction page.
  * When I'm on the `projects/:id` page:
    * I can leave a comment at the bottom of the page.
      * So that I can let others know what I think about those instructions.

### Reading comments on a project instruction page

* As a logged in _or_ logged out user, I want to be able to see the comments left for a project instruction page.
  * When I'm on the `projects/:id` page:
    * I can see a list of the comments that others have left on that project instruction page.
      * So that I can read others thoughts on the the instructions.

### Updating comments on a project instruction page

* As a logged in user, I want to be able to update a comment I leave on a project instruction page.
  * When I'm on the `projects/:id` page:
    * I can click "Edit" to make permanent changes to the comment I have posted.
      * So that I can correct any errors I have made to that comment.

#### Deleting comments on a project instruction page

* As a logged in user, I want to be able to delete a comment I have left on a project instruction page.
  * When I'm on the `projects/:id` page:
    * I can click "Delete" to permanently delete a comment I have made.
      * So that I can remove a comment if I no longer want others to see it.