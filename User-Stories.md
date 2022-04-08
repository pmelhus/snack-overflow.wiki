[CREATE](./user-stories#create)
[READ](./user-stories#read)
[UPDATE](./user-stories#update)
[DELETE](./user-stories#delete)

# CREATE

## As an unauthorized user, I want to be able to sign up for Snack Overflow via a signup form, so that I can access this website.
### _(creating a profile)_

### **Acceptance Criteria**

* User can access a registration page through a link on the home page.
* Button on homepage that redirects user to form
* Form will validate email, username, and password before creation
* if Form is accepted, redirects them back to the main area of posts
* User can access their information and profile via the User table (with proper credentials)
* User is now able to sign in and view questions/answers

## As a logged-in user, I want to be able to ask a question so I can gather ideas about new snacks or perfecting snack recipes.
### _(asking questions)_ 
### Acceptance Criteria

* User are redirected to '/questions/ask' through button in the header of the main page.
* User can access a form with required fields for title and body.
* User can optionally add tags or links to images on this form.
* User can click submit to have their question displayed to the public.
* If user does not fill out required information, errors are displayed and values are maintained for user to make necessary changes.
* User can preview their question before submitting it.
* User can click cancel to redirect to the home page.
* User is redirected to the home page.

## As a logged-in user, I want to be able to answer questions to help out the Snack Overflow community and show off my expertise. 
### _(answering questions)_
* Non-logged-in-users are prompted to log in or register in order to submit answers.
* A form appears below the given question when logged-in users click the answer button.
* Users are required to type out a body in the form's text area block to their answer in order to submit.
* Body of answer must have a minimum of 20 characters. 
* Answers will appear on the same page as the question it relates to and will be linked to question by its ID.
* Users can preview their answers (and have a final opportunity to edit before submission).
* BONUS: Users can add blocks of code to their answers. 

## As a logged-in user, I want to be able to vote on answers so I can ensure other users are more likely to see answers I know are valid and correct.
### _(voting on answers)_
* Non-logged-in users are prompted to sign in or register if they attempt to vote on an answer.
* Logged-in users will be able to add 1 to an answer's score by clicking on the up arrow next to the answer's score.
* Logged-in users will be able to subtract 1 from an answer's score by clicking on the up arrow next to the answer's score.
* Scores on answers are calculated by subtracting downvotes from upvotes.
* Scores will be displayed next to questions. 

# READ

## As a user, I want to be able to access user profiles, including my own, so I can see the contributions they've made to the site.
### _(reading user's contributions)_
* I am able to click on a user's name in any question or answer in order to access their profile page.
* I am able to view their activity and profile in separate in separate tabs
* I am able to see a single user's site activity.
* I am able to see a single user's profile information.
* I am able to see questions this user has asked.
* I am able to see answers this user has given.
* I am able to order both questions and answers by recency and by score.

## As an interested user, I want to view questions so I can either find answers to questions I may already have or provide answers to questions I know the answer to.
### _(reading questions)_
* I am able to view the most recently asked questions across all topics on the home page.
* I am able to search through questions by keywords.
* I am able to see how many answers any given question has. 
* I am able to click on the title of a question in order to view the answers others have already provided.
* I am able to see the date/time the question was posted.
* BONUS I am able to search through questions based on their tags.


### _(reading answers)_
* I am able to view the highest voted answers for a question on that questions page.
* I am able to see how many answers any given question has. 
* I am able to view the answers when I access a questions page.
* I am able to see the date/time the answer was posted.

### _(reading votes)_
* I am able to see the scores of the answers when I access a question page.

# UPDATE
## As an authorized user I may want to edit a question/answer/vote.

### _(updating questions)_
* I am able to edit a question that I asked. 
* I am able to select from the answers to a question I have asked and give it a status of 'verified'.
* I am only able to edit a certain amount of characters in a question body after the question has been answered.

### _(updating answers)_ 
* I am able to update an answer i posted
* I am not able to edit an answer after its been verified.

### _(updating votes)_
* I am able to change a previously generated vote to the opposite (+2/-2 user score)

### DELETE
## As an authorized user I may want to delete questions/answers/votes because the same question/answer had been asked before.

### _(deleting questions)_
* I am able to destroy a question I have posted
* I receive a confirmations prompt before the operation is completed

### _(deleting answers)_
* I am able to destroy an answer I have created
* I receive a confirmations prompt before the operation is completed

### _(deleting votes)_
* I am able to destroy a previously generated vote by clicking on it again (+1/-1 user score)

### _(deleting account)_
* I am able to delete my account
* I receive a confirmations prompt before the operation is completed






