_This is the documentation of the express.js server API._
### /api/user
* **get** returns a user.
* **put** update a user.
* (**delete** delete a user.)
* **post** create a user. returns: **valid**, send parameter: **registerUser** 
### /api/username
* **get** checks if a username is available. returns: "Username not taken" or "Username taken"
### /api/authentication
* **post** make a login, server will return a cookie.
* **delete** logout, server will delete cookie.
### /api/application
* **get** returns list **userApplication**s, send parameters: **listCompetenceID**,  **availability** , **name**, **applicationDate**.
* **put** update a application returns: **valid**, send parameter: **status**  
* (**delete** delete a application)
* **post** create a application, returns: **valid**, send parameters: **userApplicaton**.

### /api/competence
* **get** returns a list of applications as: list **competence**,

_**userApplication**: Time period that the applicant can work for, application date, competence, name, status.  
**user**: First name, last name and application date.  
**registerUser**: First name, last name, email address, date of birth, username, password.  
**vaild**: Boolean for if the request was successfully made.  
**competence**: list of competences {competence_id, name}.  
**availability**: {startDate: date, endDate: date}.  
**applicationDate**: {startDate:date, endDate: date}.  
**status**: 0,1,2 for unhandled, accepted, rejected_


