# USERS

## Splash Page

## Sign Up

As an unregistered user, I want to be able to CREATE an account to sign in in order to interact with the web application.
### Acceptance Criteria
* When I’m on the `/signup` page:
* Signup form includes space for email/username, and password.
* If invalid data is entered the user gets an error message.
* User is automatically logged in so I can access the site’s functionality.

## Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.

* * When I'm on either the `/signup` or `/login` pages:

* * I can click on a Demo User button to log me in and allow me access as a normal user.

* * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log in
As a registered and unauthorized user, I want to be able to log-in to the website via a log-in form.
### Acceptance Criteria
#### When I'm on the /login page:
* I would like to be able to enter my email and password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the log-in form.
#### When I enter invalid data on the log-in form:
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
* So that I can try again without needing to refill forms I entered valid data into.

## Log Out
### Acceptance Criteria
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
#### While on any page of the site:
* I can log out of my account and be redirected to the home page.
* So that I can easily log out to keep my information secure.

## Home Page
As a logged in user, I would like to see my tasks along with their messages.

## Tasks
I would like to be able to see tasks that I have created or have been assigned to me for rent in particular areas.
### Acceptance Criteria
* Tasks will show details such as priority, color and due dates.
* Tasks can be viewed individually in order to edit their content or delete them.

## Messages
As a logged in user, I would like to be able to create edit and delete messages between friends I follow. This functionality will be incorporated with websockets.
### Acceptance Criteria
* On the bottom right hand side of the page, there is a bar to pop open, which will display friends and new/old message.
* User can send new messages to friends and edit those messages.
* Friends can send new messages to user and edit those messages.
* Friends can be added in this section by username/email.