# API Documentation

## API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### QUESTIONS

<!-- Front End -->

* A logged-in or logged-out user can see a list of all the questions

    * `GET /api/questions`


* A logged-in or logged-out user can click on a question thread to see the thread's contents

    * `GET /api/questions/:id`

*


BACK END STUFF
delete a question
`DELETE /api/questions/:id`

edit a question
`DELETE /api/questions/:id`

delete a response (a div has an id corresponding to the response)
`DELETE /api/responses/:id` (is this right?)

edit a response
`PATCH /api/responses/:id` (it might need to be PUT?)

upvote/downvote on a question
`POST /api/questions/:id`

upvote/downvote on a response
`POST /api/responses/:id`


FRONT END STUFF
sign-up
`GET /users/signup`
`POST /users/signup`

log-in
`GET /users/login`
`POST /users/login`

log-out
`GET /users/logout`

create question
`GET /questions/`

respond to a question
`POST /questions/:id/response/submit`



/questions

    * shows all the questions

/questions/:id

    * shows a specific question

/users

    * shows all the users

/users/signup

    * signs up a new user
