# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## fetchThisTask

* A logged in user can create, retrieve or edit a fetchThisTask with visible confirmation without causing a refresh/redirect. They may also delete one of their own fetchThisTask, removing it from the list of visible fetchThisTask without causing a refresh/redirect. 
  
  * `POST /api/fetchThisTask/:id/thisTask`
  * `GET /api/fetchThisTask/:id/thisTask`
  * `PUT /api/fetchThisTask/:id/thisTask`
  * `DELETE /api/fetchThisTask/:id`

## fetchThisList

* A logged in user can edit a fetchThisTask or complete a fetchThisTask with visible confirmation without causing a refresh/redirect.

  * `POST /api/fetchThisTask/:id/thisTask`
  * `POST /api/fetchThisTask/:id/thisTask`
  * `DELETE /api/fetchThisTask/:id/thisTask`
  * `DELETE /api/fetchThisTaskDetail/:id/thisTask`
