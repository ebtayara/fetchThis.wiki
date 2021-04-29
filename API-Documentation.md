# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## fetchThisTaskDetail

* A logged in user may delete one of their own fetchThisTaskDetail, removing it from the list of visible fetchThisTaskDetail without causing a refresh/redirect.

  * `DELETE /api/fetchThisTaskDetail/:id`

## fetchThisTaskDate

* A logged in user can edit a fetchThisTaskDetail or complete a fetchThisTask with visible confirmation without causing a refresh/redirect.

  * `POST /api/fetchThisTask/:id/thisTask`
  * `POST /api/fetchThisTaskDetail/:id/thisTask`
  * `DELETE /api/fetchThisTask/:id/thisTask`
  * `DELETE /api/fetchThisTaskDetail/:id/thisTask`
