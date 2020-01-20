_This is the documentation of the flask server API._
### Request /user
* _get _returns a user.
* _put _update a user.
* _delete _delete a user.
* _post _create a user.
### /login
* _post _make a login, server will return a cookie.
### /application
* _get _returns a userApplication, send parameters: **user**.
* _put _update a application
* _delete _a application
* _post _create a application, send parameters: **userApplicaton**, return: valid
### /listApplication
* _get _returns a list of applications as: **user** list, send parameter: **userApplication**.

_**userApplication**: Time period that the applicant can work for, application date, competence, name, status.  
**user**: First name, last name and application date_
