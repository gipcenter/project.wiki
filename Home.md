Welcome to the project wiki!

# responsible for user authentication and registration Page
File Address : activities/Auth/Auth.php
The following is the content of the Auth.php file:

The file contains a PHP class named "Auth" which is responsible for user authentication and registration functionalities. The class has several methods including "redirect", "redirectBack", "hash", "random", "activationMessage", "forgotMessage", "sendMail", "register", "RegisterStore", "activation", "login", "checkLogin", "checkAdmin", "logOut", "forGot", "forgotRequest", and "resetPasswordView".

The "redirect" and "redirectBack" methods are used to redirect the user to the specified URL or to the previous page.

The "hash" method uses the PHP password_hash function to hash the password.

The "random" method generates a random string.

The "activationMessage" and "forgotMessage" methods generate email messages to be sent to the user for activating their account or resetting their password.

The "sendMail" method is responsible for sending emails using the PHPMailer library.

The "register" and "login" methods are used to display the registration and login forms.

The "RegisterStore" method is used to process the registration form data and insert it into the database.

The "activation" method is used to activate the user's account using the verification token.

The "checkLogin" method checks the user's login credentials and redirects them to the appropriate page.

The "checkAdmin" method checks if the user is an admin and redirects them to the appropriate page.

The "logOut" method is used to log the user out of their account.

The "forGot" method is used to display the forgot password form.

The "forgotRequest" method is used to send an email to the user with a password reset link.

The "resetPasswordView" method displays the password reset form.
