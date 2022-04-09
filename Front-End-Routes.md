## Home Page
This page displays prompts to sign in, sign up, and gives a bit of information about the website. Logged in users will be given a set of some of the top questions asked (ordered by most answers/likes)

* GET /

**/**

## Nav Bar
This bar will show up at the top of the layout for most pages. Users can click links in the nav bar to login, demo login, register, view users, and ask questions

* GET /users

* GET /users/login

* GET /users/signup

* GET /questions

* GET /users/logout

**GET /users/login**

## Login Page
This page displays a log-in form for users to access their profiles.

* GET /users/login
* POST /users/login

## Logout Page
This page confirms users logging out of the session.

* POST /users/logout

**GET /users/signup** 

## Registration Page
This page displays a registration form to sign up as a user.

* GET /users/login
* POST /users/signup

**GET /questions**

## Questions Page
This page displays a list of questions posted by users.

* POST /questions
* GET /users/:id
* GET /questions/:id

**GET /questions/:id**

## Individual Question page

* GET /questions
* POST /answers
* POST /questions/:id/delete
* POST /answers/:id/delete
* POST /questions/:id/edit

# API routes

## Answers

A logged-in user may delete and update their answers dynamically on the page without causing a refresh/redirect.

* PUT /api/answers/:id
* DELETE /api/answers/:id

## Votes

A logged-in user may post, delete, and update their vote dynamically on the page without causing a refresh/redirect.

* POST /api/votes
* DELETE /api/votes/:id
* PUT /api/votes/:id



