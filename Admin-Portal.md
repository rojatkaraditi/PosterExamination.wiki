This is the Admin Portal Website. Only admins can login to this website. And the admins are able to see three things

1. Scoreboard
2. Teams
3. Examiners

1. ## **Login**

### `Design`

<img src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/Login.png" alt="pLogin Page" width="800" height="600">

As shown in the above screenshot, this is the login page for the admin portal.

> The admin needs to enter the username and password to enter the portal.
> Only admins can enter this portal. 
> If a username or password is wrong it will not let the user enter the potal.

### `Implementation`

> The login page has username and the password.
> The admin has to enter the username and password in order to enter the portal.
> Once a valid username and password is entered, a token is generated for the admin and is stored in the cookie. 

### `Data Design`

> * When the site is loaded the browser checks for the cookie. If the cookie is present in the browser the client sends the cookie to the server and the server checks if the token present in the cookie is still valid. If it is valid then the server sends an ok response to the client and the browser redirects the page to the homepage. 
> * The user cannot hit on any other page other if the token is not valid.

A screenshot indicating the message from the server if the user hits on a different page when there is no valid token is displayed as below.

<img src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/AuthenticationError.png" alt="Authentication Error Alert" width="800" height="600">

2. ## **Homepage**

### `Design`

<img src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/Scoreboard.png" alt="Scoreboard Page" width="800" height="600">

As shown in the above screenshot, the scoreboard page has a table which has pagination and the search feature enabled.

### `Implementation`

> The scoreboard page displays the team with their scores.
> The scores are sorted in descending order so the team having the highest score is displayed first.
> Any examiner can evaluate the team so the scores are the average of all examiners score.
> Clicking on the plus button on every row displays the list of examiners who have evaluated this particular team.
> If there are no examiners who have evaluated the team then it shows no examiners have evaluated the team.

### `Data Design`

> * If there are no team present, no data is available will be displayed in the table.
> * The table columns can be sorted.
> * We have used datatable.js library for the table.
> * Session Expiry error is handled for this page.

3. ## **Create/View Team**

### `Design`

<img src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/Team.png" alt="Create/View Team Page" width="800" height="600">

As shown in the above screenshot, the Create/View page has a table to display the teams. The table has pagination and the search feature enabled.

### `Implementation`

> The Create/View Team page displays all the teams.
> The admin can create a new team by adding the team information in the left side division as shown in the screenshot.
> The admin can add a new field for the new student by clicking on the plus button and the same for removing a field by clicking on the minus button

### `Data Design`

> * If there are no team present, no data is available will be displayed in the table.
> * The table columns can be sorted.
> * We have used datatable.js library for the table.
> * Session Expiry error is handled for this page.
> * No two teams can have the same name
> * A team should consist of at least one student to max 4 students.
> * Errors thrown by the server are handled
> * Every row has a Get QR Code option. Clicking on the get Qr code displays the QR code for the particular team as shown in the screenshot above.

4. ## **Create/View Examiners**

### `Design`

<img src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/Examiners.png" alt="Create/View Examiners Page" width="800" height="600">

As shown in the above screenshot, the Create/View page has a table to display the teams. The table has pagination and the search feature enabled.

### `Implementation`

> The Create/View Team page displays all the examiners.
> The admin can create a new examiner by adding the team information in the left side division as shown in the screenshot.

### `Data Design`

> * If there are no examiner present, no data is available will be displayed in the table.
> * The table columns can be sorted.
> * We have used datatable.js library for the table.
> * Session Expiry error is handled for this page.
> * No two examiner can have the same email id.
> * Errors thrown by the server are handled.
> * The admin is required to add the examiner first name, last name, email and password to create an examiner.
> * Every row has a Get QR Code option. Clicking on the get Qr code displays the QR code for the particular examiner as shown in the screenshot above.

5. ## **Extras**

### `Cookies`

<img src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/Cookie.png" alt="Cookie" width="800" height="600">

The above screenshot shows the token is saved in the form of a cookie which is used for validation when loading the webpage.

### `Token Expiry`

<img src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/Cookie.png" alt="Cookie" width="800" height="600">

The above screenshot shows the alert message that comes from the server when the token is expired.

6. ## **Endpoints**

1. ### **/homepage**

> * Takes to the scoreboard page which is explained in the second section.
> * Before this page is loaded a middleware is called which checks for the token expiry. If the token is not expired then the middleware is passed and the admin moved to this homepage page.

2. ### **/teams**

> * Takes to the teams page which is explained in the third section.
> * Before this page is loaded a middleware is called which checks for the token expiry. If the token is not expired then the middleware is passed and the admin moved to this teams page.

3.. ### **/examiners**

> * Takes to the examiners page which is explained in the fourth section.
> * Before this page is loaded a middleware is called which checks for the token expiry. If the token is not expired then the middleware is passed and the admin moved to this examiners page.