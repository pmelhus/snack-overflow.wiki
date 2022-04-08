## Nav Bar
This bar will show up at the top of the layout for most pages. Users can click links in the nav bar to login, register, view users, and ask questions

GET /

GET /users

GET /users/login

GET /users/signup

GET /questions

## Home Page
This page displays prompts to sign in, sign up, and gives a bit of information about the website. Logged in users will be given a set of some of the top questions asked (ordered by most answers/likes)

**GET /**
**GET /users/:id**
**GET /questions**

## Login Page
This page displays a log in form

**GET /users/login**
**POST /users/login**

Registration Page

GET /users/signup

* Log In ... /login
* Register ... /register
* Profile Page ... /:id(\\d+)

Question page
/questions...
* Ask a question ... /ask
