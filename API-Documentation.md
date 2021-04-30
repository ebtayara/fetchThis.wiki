# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## fetchThisList

* A logged in user can create, retrieve or edit a fetchThisList with visible confirmation without causing a refresh/redirect. They may also delete one of their own fetchThisList, removing it from the list of visible fetchThisList without causing a refresh/redirect. 
  
  * `POST /api/list/:id`
  * `GET /api/list/:id`
  * `PUT /api/list/:id`
  * `DELETE /api/list/:id`

## fetchThisTask

* A logged in user can create or edit a fetchThisTask with visible confirmation without causing a refresh/redirect. They may also delete one of their own fetchThisTask, removing it from the list of visible fetchThisTask without causing a refresh/redirect. 

  * `POST /api/task/:id`
  * `PUT /api/task/:id`
  * `DELETE /api/task/:id`

## fetchThisSummary

* A logged in user can retrieve with visible confirmation without causing a refresh/redirect.

  * `GET /api/summary/:id`

## fetchThisSearch

* A logged in user can search for the tasks associated with their currently selected list.

  * `GET /api/search/:id`
