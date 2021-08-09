# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## fetchThisList

* A logged in user can create, retrieve or edit a fetchThisList with visible confirmation without causing a refresh/redirect. They may also delete one of their own fetchThisList, removing it from the list of visible fetchThisList without causing a refresh/redirect. 
 
  * `GET /api/lists`
  * `GET /api/lists/:id`
  * `GET /api/lists/add`
  * `GET /api/lists/delete`
  * `POST /api/lists/add`
  * `POST /api/lists/:id`
  * `POST /api/lists/:id/edit`
  * `POST /api/lists/delete/:id`
  * `DELETE /api/lists/delete/:id`

## fetchThisTask

* A logged in user can create or edit a task with visible confirmation without causing a refresh/redirect. They may also delete one of their own task, removing it from the list of visible tasks without causing a refresh/redirect. 

  * `GET /api/tasks`
  * `GET /api/tasks/:id`
  * `GET /api/tasks/:id/edit`
  * `GET /api/tasks/:id/completeTask`
  * `GET /api/tasks/:id/delete`
  * `POST /api/tasks`
  * `POST /api/tasks/:id/edit`
  * `POST /api/tasks/:id/delete`
  * `PUT /api/task/:id`
  * `DELETE /api/task/:id`

## Summary

* A logged in user can retrieve with visible confirmation without causing a refresh/redirect.

  * `GET /api/summary`
  * `GET /api/summary/:id`

## Search

* A logged in user can search for the tasks associated with their currently selected list.

  * `GET /api/search`
  * `GET /api/search/:searchString`
