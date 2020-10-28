# Note:- The mobile app is only used by poster examiners.<br>

The App consist of 4 screens
- [Login Page](https://github.com/rojatkaraditi/PosterExamination/wiki/Android-Application#login-page)
- [QR-code Scanner](https://github.com/rojatkaraditi/PosterExamination/wiki/Android-Application#qr-code-scanner)
- [Teams Score Activity](https://github.com/rojatkaraditi/PosterExamination/wiki/Android-Application#teams-score-activity)
- [Questions Activity](https://github.com/rojatkaraditi/PosterExamination/wiki/Android-Application#questions-activity)

## `Login page`
<img src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/login.gif" alt="pLogin Page" width="210" height="430">
<br>


The app provides authentication, using an email-id and password and QR-code login mechanism.<br>
clicking on "Login with Password" will animate and show Text Input for email and password and a login button.<br>
pressing the back button will animate back to two options of "login with password" and "login with QR-code" <br>
Examiners can login providing email and password, pressing "LOGIN" button will first check for empty validation,<br>
if not empty then it will request API for login. API will return a "Token" which will be further used for API requests.<br>
> Note: without token server will not provide any data

Pressing Login with QR-code will open a QR-code scanner which will return text from QR-Code.<br>
This text is then sent to API for Authentication. If Authenticated then Server will send the same "Token" which will be further used for API requests.

### Possible errors and how the App handles them.

     Errors               =>                App response
1. If wrong email is provided =>no such user found
2. If the wrong password is provided => username or password incorrect 
(as combination didn't match)
3. If other then examiner someone tries to login => other than examiner no one is allowed in App
4. Expired Examiner Qr-code is scanned => QR-code expired
5. IF Team QR-code is used for Login => only examiner can use this login method

## `QR-code Scanner`

<img src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/QR-Code_login.gif" alt="pLogin Page" width="210" height="430">

This Activity uses [CameraX](https://developer.android.com/training/camerax) library and shows a preview of the camera. (i.e. what camera can see currently)<br>
Activity also uses [BarcodeScanner](https://developers.google.com/ml-kit/vision/barcode-scanning/android) from "ML kit" to scan the QR-code.<br>
Using CameraX's image analysis feature passing Frame by Frame from the camera to "BarcodeScanner" for data extraction. <br> 
Once data is extracted it is sent back to Activity from which QR-Code Scanner was called/invoked (i.e. startActivityForResult(intent)) 
This Activity has a timer of 30 seconds if in 30 Seconds Camera is not pointed towards any QR-code then automatically scanning will stop to save the processing.<br>
"BarcodeScanner" is configured to only search for QR-code, hence it will not extract data from any other type of Barcode(like 1D barcode).<br>


## `Teams Score Activity`

<img src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/Team_list_activity.jpg" alt="pLogin Page" width="210" height="430">

This activity fetch teams data and show teams name and their average scores from height scoring team to lowest one.<br>
This activity has a logout button at top right corner.<br>
This activity has a button "EVALUATE A TEAM" using which the examiner can scan a QR-Code of a team and give his feedback(score).<br>
Clicking on "EVALUATE A TEAM" button will open QR-Code Scanner which then return the team token.
Using team token App request server for team information, if such team is present then the Examiner is presented with Survey/Scoring/Feedback Questions".<br>
### Possible errors and how the App handles them.

     Errors               =>                App response
1. While fetching the all team detail or a single team detail and session expired => Session Expired (and will move to login activity)
2. Scanning QR-Code other than Team QR-Code => no such team found.

## `Questions Activity`

<img src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/Question_activity.jpg" alt="pLogin Page" width="210" height="430">

<video src="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/Evaluation Video.mp4" poster="https://github.com/rojatkaraditi/PosterExamination/blob/master/Images/Question_activity.jpg" width="210" height="430" controls preload></video>


This activity provides Examiner Questions and options [Poor, Fair, Good, Very Good, Superior].<br>
which scores team from 0 to 4, where poor is 0 and superior is 4.<br>
After clicking on any option Examiner can change the and whenever he wants.<br>
For that Previous and next button will appear whenever it is possible to move to next or previous question.<br>
> Note: Examiner cannot move further without giving a response to the current solution.<br>

When Examiner has selected responses for every question and is on the last question then the next button will change into the submit button.<br>

### Possible errors and how the App handles them.

     Errors               =>                App response
1. While fetching the questions and session expired => Session Expired (and will move to login activity)
2. While submitting Evaluation of a team session expired => Session Expired (and will move to login activity)
