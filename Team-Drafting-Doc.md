

# **User Stories**

**Sign Up**

As an unregistered user, I want to be able to sign up for the service on the website.

***
* When I'm on the /signup page:
I would like to be able to enter my email, username, and password on a form.
I would like the website to log me in upon successful completion of the sign-up form. That way, I'm able to access the website with its full functionality.

* When I enter invalid data on the sign-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries, keeping the password hidden. That way, I can try again without needing to refill forms I entered valid data into.

**Log in**

Once I'm signed up, I want to be able to log in to the website via a log-in form.

***
* When I'm on the /login page:
I would like to be able to enter my email and password on a clearly laid out form.
I would like the website to log me in upon successful completion of the form.

* When I enter invalid data on the log-in form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries, except for the private password. As stated previously, I'll be able to try again without needing to refill forms I entered valid data into.






Database Schema

**users**
| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| firstName                       | string    | not null,                 |
| lastName                  | string    | not null,                 |
| email                          | string    | not null, indexed, unique |
| created_at                     | datetime  | not null                  |
| updated-at                     | datetime  | not null                  |

-join on the userId foreign key-

**password**            

| column name                       | data type | details               |
| --------------------------------- | --------- | --------------------- |
| id                                | integer   | not null, primary key |
| hashedPassword                          | string    | not null              |
| userId                            | integer   | not null, foreign key |
| created_at                        | datetime  | not null              |
| updated-at                        | datetime  | not null              |
