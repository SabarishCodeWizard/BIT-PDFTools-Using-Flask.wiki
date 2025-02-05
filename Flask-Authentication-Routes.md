<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here is the explanation in a <strong>table format</strong> for better clarity:</p>

Route | Path | Methods | Function | Process
-- | -- | -- | -- | --
Login | /login | GET, POST | login() | - GET: Displays login.html.  - POST:  1. Gets email & idToken.  2. Verifies token using Firebase.  3. Saves user_email in session.  4. Sets accepted_terms = False.  5. Redirects to /terms.  6. If authentication fails, returns 401 Unauthorized.
Register | /register | GET, POST | register() | - GET: Displays register.html.  - POST:  1. Gets name, email, phone, password, confirm_password.  2. Checks if passwords match.  3. Creates a Firebase user.  4. Sends a Thank You email.  5. Redirects to /login.  6. If registration fails, shows an error.
Logout | /logout | GET | logout() | - Clears session data.  - Redirects to /login.
Home | / | GET | home() | - If not logged in, redirects to /login.  - If terms not accepted, redirects to /terms.  - If authenticated and accepted terms, loads home.html.


<p>Let me know if you need any modifications! 😊</p></body></html><!--EndFragment-->
</body>
</html>