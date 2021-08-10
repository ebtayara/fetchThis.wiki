# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This is the fetchThis splash page that displays a custom fetchThis brand image carousel, navigation bar with login/signup, and logout buttons. 

* `GET /`
* `GET /app/login`
* `GET /app/signUp`
* `POST /app/login`
* `POST /app/signUp`
* `POST /app/logout`

## `/tasks`

This page displays a form with which a logged-in user can create, edit, view, and delete a new task.
* `GET /app/`
* `GET /app/:id`
* `GET /app/:id/edit`
* `GET /app/:id/delete`
* `GET /app/:id/completeTask`
* `POST /app/`
* `POST /app/:id/edit`
* `POST /app/:id/delete`
* `POST /app/:id/completeTask`



## `/lists`

This page displays a form with which a logged-in user can create, edit, view, and delete a new lists.
* `GET /app/`
* `GET /app/:id`
* `GET /app/:id/edit`
* `GET /app/:id/delete`
* `POST /app/`
* `POST /app/:id/edit`
* `POST /app/:id/delete`

## `/search`

The search bar is where a logged-in user can search for their tasks.
* `GET /app/`
* `GET /app/:searchString`

## `/summary`

The summary page is where a logged-in user can view their completed and incomplete tasks.
* `GET /app/`
* `GET /app/:id`


## `/summary`

The summary page is where users can view the team who developed fetchThis in a sprint week.
* `GET /app/aboutUs`
