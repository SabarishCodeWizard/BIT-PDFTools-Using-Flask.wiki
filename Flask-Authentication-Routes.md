

### **1. `/login` Route**  
**Path:** `/login`  
**Methods:** `GET`, `POST`  

#### **Function: `login()`**  
Handles user authentication using Firebase authentication.  

#### **Process:**  
- **GET Request:** Displays the `login.html` page.  
- **POST Request:**  
  1. Extracts `email` and `idToken` from the request.  
  2. Verifies the token with Firebase (`auth.verify_id_token(id_token)`).  
  3. Saves the user’s email in the session.  
  4. Initializes `accepted_terms` as `False`.  
  5. Redirects to the **terms page** (`/terms`) after successful login.  
  6. If authentication fails, returns an error with `401 Unauthorized`.  

---

### **2. `/register` Route**  
**Path:** `/register`  
**Methods:** `GET`, `POST`  

#### **Function: `register()`**  
Handles new user registration.  

#### **Process:**  
- **GET Request:** Displays the `register.html` page.  
- **POST Request:**  
  1. Collects user input: `name`, `email`, `phone`, `password`, `confirm_password`.  
  2. Checks if passwords match; otherwise, shows an error.  
  3. Creates a new Firebase user (`auth.create_user`).  
  4. Sends a **Thank You** email (`send_thank_you_email`).  
  5. Redirects to the **login page** (`/login`) after successful registration.  
  6. If registration fails, displays an error message.  

---

### **3. `/logout` Route**  
**Path:** `/logout`  
**Methods:** `GET`  

#### **Function: `logout()`**  
Logs out the user.  

#### **Process:**  
- Clears all session data (`session.clear()`).  
- Redirects to the **login page** (`/login`).  

---

### **4. `/` (Home) Route**  
**Path:** `/`  
**Methods:** `GET`  

#### **Function: `home()`**  
Handles the homepage display and checks user authentication.  

#### **Process:**  
- If the user **is not logged in**, redirects to `/login`.  
- If the user **has not accepted terms**, redirects to `/terms`.  
- If authenticated and terms are accepted, loads `home.html`.  