# Note:- The mobile app is only used by poster examiners.<br>

## Login page
/////
add image of login page 
/////<br>
The app provides authentication, using an email-id and password and QR-code login mechanism.<br>
clicking on "Login with Password" will animate and show Text Input for email and password and a login button.<br>
pressing the back button will animate back to two options of "login with password" and "login with QR-code" <br>
Examiners can login providing email and password, pressing "LOGIN" button will first check for empty validation,<br>
if not empty then it will request API for login. API will return a "Token" which will be further used for API requests.<br>
> Note: without token server will not provide any data

/////
add gif for qr code scanner
/////
Pressing Login with QR-code will open a QR-code scanner which will return text from QR-Code.<br>
This text is then sent to API for Authentication. If Authenticated then Server will send the same "Token" which will be further used for API requests.

### Possible error and how it is being handled

     Errors               =>                App response
1. If wrong email is provided =>no such user found
2. If wrong password is provided => username or password incorrect 
(as combination didn't match)
3. If other then examiner someone tries to login => other than examiner no one is allowed in App
4. Expired Examiner Qr-code is scanned => QR-code expired
5. IF Team QR-code is used for Login => only examiner can use this login method
