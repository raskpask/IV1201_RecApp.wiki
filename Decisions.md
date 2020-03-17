_This document will show the architectural decisions of the project._

## Code
### The program is written with React as a frontend and and express.js server as backend.
* React will be used because it's a fast way to develop a view for the user. Some members also have experience with development in react.
* The backend was switched from python to express.js since there were large problems with deploying the python application to Heroku.
### Axios is used in frontend to make requests to backend.
* The group has previous experience with axios and it can also handle RESTful requests.
### If the user logs in on another computer the previous computer will be logged. 

## Documentation
### The documentation is written in English.
* This is done because all the members of the group are used to program and write documentation in English.

## Communication
### Communication will be done in slack and messenger.
* Messenger is used to book meetings and things that needs to be communicated during none office hours.
* Slack is used to talk about programming and project problems during office hours. Slack is better to organize different topic that's why messenger isn't used all the time.


## Database
### SQL statements are entered using prepared statements.
* This is done to prevent SQL injections into the database. 
* However, there is one exception where data is entered directly as a string to enable the sending of an array to the database. This lowers the security, but this is mitigated by checking the contents of the array before entering it. 
### Database
* The database will only have added columns and tables. Nothing will be deleted so it is possible to migrate the old database to the new. It also made it easier to use the migration script and then just add a few columns and a table.
* Passwords will not be encrypted in the application to facilitate the migration of the old database.
### Internationalization
* There will be a column added to the competences table stating which language the name is written in. This together with an ID will be used to identify what competences will be shown to the user. If there is no competence matching the users language the first competence with that ID will be shown.
* Languages are represented on the following format 'language name code - country code'. The names will be written according to ISO 639-1, and the countries according to ISO 3166-1 alpha-2.

## Testing
### API
* The api will be tested during CI using the application Postman. This will be the only automated testing, and we are treating the server as a black box. Theses tests will give a stack trace when something does not work, so they can be used to find the errors. 
* The frontend will be tested manually. The application will be tested manually in the four major browser before the development branch is merged into the master branch. 

## Logging
* Log if an error is thrown.
** Connection errors
** Internal server error