# MVP Feature List


fetchThis, a Remember the Milk clone, is a web application that allows users to store detailed tasks that can be viewed, updated, and deleted.

1. New account creation, log in, log out, and guest/demo login
- Users can sign up, log in, and log out.
- Users cannot create, edit, or search tasks without logging in.
- Logged in users are directed to their home page where users can navigate to their list or summary page, the search bar, as well as the 'Meet the Developers' page.
- Logged out users are directed to the splash page where they can login.

2. Lists
- Logged in users can retrieve their lists on "/lists".
- Logged in users can create lists on "/lists/add".
- Logged in users can edit their lists on "/lists/:id/edit".
- Logged in users can delete their lists on "/lists/delete/:id".

3. Tasks
- Logged in users can create tasks on "/tasks/".
- Logged in users can edit their tasks on "/tasks/:id/edit".
- Logged in users can delete their tasks on "/tasks/:id/delete".
- Logged in users can complete their tasks on "/task/:id/completeTask".

4. Summary
- Logged in users can retrieve their completed and incomplete tasks on "/summary".

5. Search
- Logged in users can search for their tasks associated with their currently selected list on "/search".

6. Hosting on Heroku
- Users can have access to fetchThis API via http://fetchthis.herokuapp.com/ 
