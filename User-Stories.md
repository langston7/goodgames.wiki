# User Stories

## Users

### User Stories 1 - Login

* As an unauthorized user, I want to be able to log in using a form, so I can access my private gameshelves.
  * When I'm on the `/login` page:
    * I would like to be able to enter my username and preferred password in a form order to login.
  * When I enter an invalid username or password on the login form:
    * I would like the website to inform me of any validations I failed and
    * Fill any entries with the information added previously except for the password field
  * When I successfully fill out the username and password with valid login criteria
    * I would like the website to redirect me to the home page '/'

### User Stories 2 - Sign Up

* As an unauthorized user, I want to be able to sign up a new account under a new username and password using a form
  * When I'm on the `/sign-up` page:
    * I would like to be able to enter a chosen username and preferred password in a form order to create an account with that username and password.
  * When I press the Sign Up button with an empty username on the Sign Up form:
    * Then the page will show a validation error of the missing username field
  * When I press the Sign Up button with a username that already exists in the database:
    * Then the page will show a validation error of the username already existing
  * When I successfully fill out the Sign Up form username and password fields with valid criteria
    * I would like the website to redirect me to the home page '/'

### User Stories 3 - Demo User

* As an unregistered and unauthorized user, I want to see a easy to find button on both the /sign-up and /login pages that allows me to continue browsing the site as a guest user, without having to sign up or login
  * When I click on the demo user button
    * I would like to be logged in as a normal user to test the site's functionality