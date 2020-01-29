## Register
### First Name 
* Must be longer than 0 characters
* Must only contain Unicode characters
### Last Name
* Must be longer than 0 characters.
* Must only contain Unicode characters.
### Emailhttps://github.com/raskpask/IV1201_RecApp/wiki/_new
* Must be longer than 0 characters.
* Must be a valid email on the form 'abc@de.fg'
### Date
* Must be a date picked from the calendar.
* The date cannot be from later than today.
### Username
* Must be longer than 0 characters.
* Must only contain alphanumeric characters.
* Must be unique. Validate this against the database.
### Password
* Must be longer than 6 characters.
* Must only contain unicode characters

## Application
### Competence
* The user must choose a competency that is on the list.
* The user must enter a valid number of years. They can be on the form xx.yyy or xx,yyy, where x and y are integers.
### Availability
* The dates must be picked with the date picker. 
* The start date must be later than the end date.
* The dates should be in an acceptable range. The range is not yet decided.
* Before the application is submitted it must be verified in the frontend.
### List applications
* The user can search for
  * Name
  * Availability period
  * Competence
  * Application date
* All fields can be left blank. In that case a default value will be assigned in the backend. 
* Availability period must be two dates if used.
* The start date must be earlier or equal to the end date.
* The name field must be written in unicode characters. 
* Competences shall be picked from a list of competences.
* Application date is picked from a calendar.
 The start date must be earlier or equal to the end date.
