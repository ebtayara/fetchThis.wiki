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

This page displays the ten most recent fetchThisTasks and their fetchThisTaskCost, as well as a navigation bar with login/signup or logout buttons.  Each fetchThisTask has an update and delete button _if it belongs to the currently logged in user_.  Logged in users can fetchThisTaskCost the fetchThisTasks on this page.

* `GET /`
* `POST /fetchThisTask/:id/fetchThisTaskCost`
* `DELETE /fetchThisTask/:id/fetchThisTaskCost`

## `/fetchThisTask`

This page displays a form with which a logged in user can craft a new fetchThisTask, as well as a navigation bar with login/signup or logout buttons.

* `POST /fetchThisTask`

## `/fetchThisTask/:id`

This page displays individual fetchThisTasks with associated fetchThisTaskDetails and fetchThisTaskCosts, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the fetchThisTask, this page also displays an update and delete button.  Logged in users can add fetchThisTaskCost on this page. The logged in owners of those fetchThisTaskDetails can update or delete them.

* `GET /fetchThisTask/:id`
* `POST /fetchThisTask/:id/fetchThisTaskCost`
* `DELETE /fetchThisTask/:id/fetchThisTaskCost`
* `POST /fetchThisTask/:id/fetchThisTaskDetail`
* `DELETE /fetchThisTask/:id/fetchThisTaskDetail`
