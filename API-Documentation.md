# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## fetchThisList

* A logged in user can create, retrieve or edit a fetchThisList with visible confirmation without causing a refresh/redirect. They may also delete one of their own fetchThisList, removing it from the list of visible fetchThisList without causing a refresh/redirect. 
  
  * `POST /api/fetchThisList/:id/thisList`
  * `GET /api/fetchThisList/:id/thisList`
  * `PUT /api/fetchThisList/:id/thisList`
  * `DELETE /api/fetchThisList/:id/thisList`

## fetchThisTask

* A logged in user can create or edit a fetchThisTask with visible confirmation without causing a refresh/redirect. They may also delete one of their own fetchThisTask, removing it from the list of visible fetchThisTask without causing a refresh/redirect. 

  * `POST /api/fetchThisTask/:id/thisTask`
  * `PUT /api/fetchThisTask/:id/thisTask`
  * `DELETE /api/fetchThisTaskDetail/:id/thisTask`

## fetchThisSummary

* A logged in user can retrieve or edit a fetchThisSummary with visible confirmation without causing a refresh/redirect. They may also delete one of their own fetchThisSummary, removing it from the list of visible fetchThisSummary without causing a refresh/redirect. 

  * `GET /api/fetchThisSummary/:id/thisSummary`
  * `PUT /api/fetchThisSummary/:id/thisSummary`
  * `DELETE /api/fetchThisSummary/:id/thisSummary`

## fetchThisSearch

* A logged in user can create or edit a fetchThisSearch with visible confirmation without causing a refresh/redirect. They may also delete one of their own fetchThisSearch, removing it from the list of visible fetchThisSearch without causing a refresh/redirect. 

  * `POST /api/fetchThisSearch/:id/thisSearch`
  * `PUT /api/fetchThisSearch/:id/thisSearch`
  * `DELETE /api/fetchThisSearch/:id/thisSearch`
