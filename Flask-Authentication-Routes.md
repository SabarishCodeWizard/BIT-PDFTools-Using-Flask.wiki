<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here is the information presented in a professional table format:</p>

Route | Path | Methods | Description | Process
-- | -- | -- | -- | --
Login | /login | GET, POST | Handles user authentication via Firebase. | - GET: Renders login.html.  - POST: Retrieves email and idToken, verifies with Firebase, stores session data, and redirects to /terms.  - If authentication fails, returns a 401 Unauthorized error.
Register | /register | GET, POST | Handles new user registration. | - GET: Renders register.html.  - POST: Collects user details (name, email, phone, password).  - Validates password confirmation.  - Creates a Firebase user (auth.create_user).  - Sends a Thank You email (send_thank_you_email).  - Redirects to /login upon successful registration.  - Displays an error if registration fails.
Logout | /logout | GET | Logs out the user and clears session. | - Clears session data (session.clear()).  - Redirects to /login.
Home | / | GET | Displays the home page after verifying authentication and terms acceptance. | - If not logged in, redirects to /login.  - If terms not accepted, redirects to /terms.  - If authenticated and terms accepted, renders home.html.


<p>This format ensures clarity and professionalism in presenting Flask authentication routes. 🚀</p></body></html><!--EndFragment-->
</body>
</html>