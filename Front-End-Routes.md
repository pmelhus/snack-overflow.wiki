## Home Page
This page displays prompts to sign in, sign up, and gives a bit of information about the website. Logged in users will be given a set of some of the top questions asked (ordered by most answers/likes)

GET /

**/**

## Nav Bar
This bar will show up at the top of the layout for most pages. Users can click links in the nav bar to login, demo login, register, view users, and ask questions

GET /users

GET /users/login

GET /users/signup

GET /questions

GET /users/demo

**/users/login**

## Login Page
This page displays a log-in form for users to access their profiles.

GET /users/login
POST /users/login

## Logout Page
This page confirms users logging out of the session.

GET /users/logout

**/users/signup**

## Registration Page
This page displays a registration form to sign up as a user.

GET /users/signup
POST /users/signup

**/questions**

## Questions Page
This page displays a list of questions posted by users.

GET /questions
POST /questions

**/questions/:id**

## Individual Question page

GET /questions/:id
POST /questions/:id/answers
DELETE /questions/:id
DELETE /questions/:id/answers/:id
PUT /questions/:id
PUT /questions/:id/answers/:id
POST /questions/:id/answers/:id/votes
DELETE /questions/:id/answers/:id/votes/:id
PUT /questions/:id/answers/:id/votes/:id




