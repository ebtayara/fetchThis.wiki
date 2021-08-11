**Sign Up**

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    - When I'm on the `/signup` page:
        - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the sign-up form.
            - So that I can seamlessly access the site's functionality
    - When I enter invalid data on the sign-up form:
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - I can try again without needing to refill with my email.

**Log in**

- As a registered and unauthorized user, I want to be able to log-in to the website via a log-in form.
    - When I'm on the `/login` page:
        - I would like to be able to enter my email and password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the log-in form.
            - I can seamlessly access the site's functionality
    - When I enter invalid data on the log-in form:
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my email and not my password.
            - I can try again without needing to refill forms with my email.

**Demo User**

- As an unregistered and unauthorized user, I would like an easy to find and clear button on the navigation bar for`/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
    - When I'm on either the `/signup` or `/login` pages:
        - I can click on a Demo User button to log me in and allow me access as a normal user.
            - I can test the site's features and functionality without needing to stop and enter credentials.

**Log Out**

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    - While on any page of the site:
        - I can log out of my account and be redirected to a page displaying recent FetchThisTask.
            - I can easily log out to keep my information secure.
## **Lists**

**Create a Lists**

- As a logged in user, I want to be able to post a new list.
    - When I'm on the `/lists` page:
        - I can write and submit a new list.
            

**Viewing Lists**

- As a logged in user I can view all lists.
            

**Updating Lists **

- As a logged in user, I want to be able to edit my lists by clicking an Edit button associated with the list.
    - When I'm on the `/lists`, `/lists/:id`, or `/lists/:id/edit pages:
        - I can click "Edit" to make permanent changes to list I have posted.
            - I can update the text content in my list.

**Deleting Lists**

- As a logged in user, I want to be able to delete my list by clicking a Delete button associated with the list.
    - When I'm on the `/lists`, `/lists/:id`, or `/lists/:id/delete` pages:
        - I can click "Delete" to permanently delete a list I have posted.
            - When I realize I shouldn't have a list for something, I can easily remove it.


## **Tasks**

**Create a Task**

- As a logged in user, I want to be able to post a new task.
    - When I'm on the `/tasks` page:
        - I can write and submit a new task.
            

**Viewing FetchThisTask**

- As a logged in user I can view all tasks.
            

**Updating Tasks **

- As a logged in user, I want to be able to edit my tasks by clicking an Edit button associated with the task.
    - When I'm on the `/tasks`, `/tasks/:id`, or `/users/:id/edit pages:
        - I can click "Edit" to make permanent changes to task I have posted.
            - I can update the text content in my task.

**Deleting FetchThisTask**

- As a logged in user, I want to be able to delete my task by clicking a Delete button associated with the task.
    - When I'm on the `/tasks`, `/tasks/:id`, or `/tasks/:id/delete` pages:
        - I can click "Delete" to permanently delete a FetchThisTask I have posted.
            - When I realize I shouldn't have a FetchThisTask for something, I can easily remove it.
