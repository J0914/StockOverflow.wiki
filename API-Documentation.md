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

delete a response
`DELETE /api/questions/:id/responses/:resid` (is this right?)

upvote/downvote
`POST /`


FRONT END STUFF
sign-up

log-in

log-out

create question

respond to a question

up/downvote
