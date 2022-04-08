## API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

**Votes**

A logged-in user may post, delete, and update their vote dynamically on the page without causing a refresh/redirect.

* POST /api/questions/:id/answers/:id/votes
* DELETE /api/questions/:id/answers/:id/votes/:id
* PUT /api/questions/:id/answers/:id/votes/:id

**Answers**

A logged-in user may edit/delete their answers dynamically on the page without causing a refresh/redirect.

* PUT /api/questions/:id/answers/:id
* DELETE /api/questions/:id/answers/:id