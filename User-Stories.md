# Homepage
As an unregistered and unauthorized user when I navigate to the homepage I want to be able to sign up for the website via a sign-up form.
I will see two buttons at the top to log in and sign up.

# Users

## Sign Up
 * When I'm on the /signup page:
   * I would like to be able to enter my email, first name, last name, username, and preferred password on a clearly laid out form
   * I would like the website to log me in upon successful completion of the sign-up form. 
   * So that I can seamlessly access the site's functionality.
 * When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
    password).
   * So that I can try again without needing to refill forms I entered valid data into.

## Log In
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
While logged out the home page features a log in button, and a sign up button.
 * When I'm on the /login page:
   * I would like to be able to enter my email and password on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the log-in form and redirect to the home page.
   * So that I can seamlessly access the site's functionality
 * When I enter invalid data on the log-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
     password).
   * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on login page to allow me to visit the site as a guest without signing up or logging in.
 * When I'm on the login page:
   * I can click on a Demo User button to log me in and allow me access as a normal user.
   * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
   * I can log out of my account and be redirected to a home page.
   * So that I can easily log out to keep my information secure.

# Posts
## Creating Posts
As a logged in user, I want to be able to create a post.

 * When I'm on the /new-post page:
   * I can create a new post.
   * So that I can add pictures, videos, and website links to it.
   * I can also add a caption to the post.

## Viewing Posts
As a logged in or logged out user, I want to be able to view a selection of the most recent posts.
 * When I'm on the /posts page:
   * I can view all my posts.
   * I can access a single post.
 * When I'm on the /post/:id page:
   * I can view the content of the post and the associated collections.
   * So that I can read and interact with the posts.

## Updating Posts
As a logged in user, I want to be able to edit my posts by clicking an Edit button associated with the post anywhere that post appears.
 * When I'm on the /posts, /posts/:id, or /users/:id/post pages:
   * I can click "Edit" to make permanent changes in the posts I have posted.
   * So that I can fix any errors I make in my posts.

## Deleting Posts
As a logged in user, I want to be able to delete my posts by clicking a Delete button associated with the post anywhere that post appears.
 * When I'm on the /posts, /posts/:id, or /users/:id/posts pages:
   * I can click Delete button to permanently delete a post I have posted.

# Collections

## Creating Collections
As a logged in user, I want to be able to create and post a collection.
 * When I'm on the /new-collection page:
   * I can create a new collection.
   * So that I can add posts to it.

## Viewing Collections
As a logged in user, I want to be able to view my collections.
 * When I'm on the /collections page:
   * I can view all my collections.
   * I can access a single collection
 * When I'm on the /collections/:id page:
   * I can view the content of the collection and the associated posts.
   * So that I can read and interact with my posts.

## Updating Collections
As a logged in user, I want to be able to edit my collections by clicking an Edit button associated with the collection anywhere that collection appears.
 * When I'm on the /collections, /collections/:id, or /users/:id/collections pages:
   * I can click "Edit" to make permanent changes in the collections I have posted.
   * So that I can fix any errors I make in my collections.

## Deleting Collection
As a logged in user, I want to be able to delete my collections by clicking a Delete button associated with the collection anywhere that collection appears.
 * When I'm on the /collections, /collections/:id, or /users/:id/collections pages:
   * I can click Delete button to permanently delete a collection I have posted.

# Comments

## Creating Comments
As a logged in user, I want to be able to create and post a comment.
 * When I'm on the /posts/:id page:
   * I can post a new comment.

## Viewing Comments
As a logged in user, I want to be able to view all comments.
 * When I'm on the /posts/:id page:
   * I can view my comment.
   * I can view all comments posted for this post.

## Updating Comments
As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with these comments.
 * When I'm on the /posts/:id pages:
   * I can click "Edit" to make permanent changes in the comments I have posted.
   * So that I can fix any errors I make in my comments.

## Deleting Comment
As a logged in user, I want to be able to delete my comment by clicking a Delete button associated with these comments. 
 * When I'm on the /posts/:id pages:
   * I can click Delete button to permanently delete a comment I have posted.

