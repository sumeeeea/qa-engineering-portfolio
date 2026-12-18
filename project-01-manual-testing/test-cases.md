# Manual Test Cases — Login

These cases cover basic login, session refresh, and logout behavior on the target website. Confirm expected behavior against the site's requirements before execution; session policies and validation messages may vary.

## Test data and safety

- Use only an authorized test account and test data.
- Refer to credentials as **valid test account**, **incorrect password**, or **invalid username**. Do not store actual usernames, passwords, or personal data here.
- Capture evidence only when permitted, and redact credentials and other sensitive information.

## Execution details

For each run, record the date, tester, browser and OS, status (`Pass`, `Fail`, or `Blocked`), actual result, and any evidence or related bug-report ID. Keep execution notes with the relevant case.

---

### TC-LOGIN-001 — Log in with valid credentials

- **Preconditions:** The login page is available. You have an authorized, active test account and are logged out.
- **Test data:** Valid test account.
- **Steps:**
  1. Open the login page.
  2. Enter the test account's username and password.
  3. Submit the login form.
- **Expected result:** Login succeeds and the authenticated area is displayed.
- **Execution:** Ran
- **Actual result / evidence / bug ID:** _Logged in as tomsmith_

### TC-LOGIN-002 — Reject an invalid username

- **Preconditions:** The login page is available. You are logged out and have an authorized test account.
- **Test data:** Invalid username and the valid test account's password.
- **Steps:**
  1. Open the login page.
  2. Enter an invalid username and the test account's password.
  3. Submit the login form.
- **Expected result:** Login is rejected, an appropriate error is displayed, and no authenticated session is created.
- **Execution:** Ran
- **Actual result / evidence / bug ID:** _ The result is error: Your username is invalid!_

### TC-LOGIN-003 — Reject an incorrect password

- **Preconditions:** The login page is available. You are logged out and have an authorized test account.
- **Test data:** Valid test account username and an incorrect password.
- **Steps:**
  1. Open the login page.
  2. Enter the test account's username and an incorrect password.
  3. Submit the login form.
- **Expected result:** Login is rejected, an appropriate error is displayed, and no authenticated session is created.
- **Execution:** Ran
- **Actual result / evidence / bug ID:** _Result: Your password is invalid!_

### TC-LOGIN-004 — Submit with an empty username

- **Preconditions:** The login page is available. You are logged out and have an authorized test account.
- **Test data:** Empty username and the valid test account's password.
- **Steps:**
  1. Open the login page.
  2. Leave the username field empty and enter the test account's password.
  3. Submit the login form.
- **Expected result:** Login is not successful. The form indicates that a username is required or otherwise prevents submission.
- **Execution:** Ran
- **Actual result / evidence / bug ID:** _Empty username: Your username is invalid!_

### TC-LOGIN-005 — Submit with an empty password

- **Preconditions:** The login page is available. You are logged out and have an authorized test account.
- **Test data:** Valid test account username and empty password.
- **Steps:**
  1. Open the login page.
  2. Enter the test account's username and leave the password field empty.
  3. Submit the login form.
- **Expected result:** Login is not successful. The form indicates that a password is required or otherwise prevents submission.
- **Execution:** Ran
- **Actual result / evidence / bug ID:** _Empty password: Your password is invalid!_

### TC-LOGIN-006 — Refresh after login

- **Preconditions:** You can log in with an authorized, active test account.
- **Test data:** Valid test account.
- **Steps:**
  1. Log in successfully.
  2. Refresh the page.
- **Expected result:** The user remains in the authenticated area if the site's session policy allows it; otherwise, the site follows its documented re-authentication behavior without exposing protected content.
- **Execution:** Ran
- **Actual result / evidence / bug ID:** _The user remains logged in after refresh._

### TC-LOGIN-007 — Log out

- **Preconditions:** You are logged in with an authorized test account and can access a protected page.
- **Steps:**
  1. Select the site's logout control.
  2. Attempt to return to the protected page using browser navigation or its URL.
- **Expected result:** The session ends. Protected content is not available after logout; the site redirects to login or otherwise indicates that authentication is required.
- **Execution:** Ran
- **Actual result / evidence / bug ID:** _The secure page remained visible when using browser Back after logout. However, refreshing the page or directly requesting the protected URL after logout redirected the user to the login page. No unauthorized access was confirmed. The behaviour is consistent with browser caching._

### TC-LOGIN-008 — Repeated failed login attempts

- **Preconditions:** The login page is available. You are logged out.
- **Test data:** Invalid login credentials.
- **Steps:**
  1. Submit invalid credentials five consecutive times.
  2. Observe the response after each attempt.
  3. Attempt to log in using valid credentials.
- **Expected result:** Invalid credentials are rejected. The application remains responsive.
- **Execution:** Ran
- **Status:** Pass
- **Actual result:** All five attempts were rejected with the same validation error. No temporary lockout occurred. The application remained responsive, and a subsequent login with valid credentials succeeded.
- **Security observation:** No temporary account lockout was observed. Whether this is a security issue depends on the application's requirements.

### TC-LOGIN-009 — Test long input values

- **Preconditions:** The login page is available. You are logged out.
- **Test data:** Username and password values containing 200 characters.
- **Steps:**
  1. Enter a 200-character username and submit the form.
  2. Enter a normal invalid username and a 200-character password.
  3. Submit the form.
  4. Observe validation messages and application responsiveness.
- **Expected result:** The application handles long input without crashing or becoming unresponsive.
- **Execution:** Ran
- **Status:** Pass
- **Actual result:** Both submissions returned the corresponding invalid-credentials validation errors. The application remained responsive.