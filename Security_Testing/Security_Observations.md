# Security Testing Observations

## Project: BugTrack – Manual Software Testing & Defect Management

**Application Under Test:** SauceDemo  
**URL:** https://www.saucedemo.com/  
**Browser:** Brave Browser  
**Operating System:** Windows 11

---

### SEC_OBS_001 — Generic Error Message for Invalid Login Credentials

**Module:** Login  
**Result:** Positive Security Observation

**Observation:**

During login testing, invalid credentials resulted in the following generic error:

"Epic Sadface: Username and password do not match any user in this service"

The application does not explicitly reveal whether the username or password is incorrect.

**Security Relevance:**

Generic authentication error messages can help reduce username enumeration risks.

---

### SEC_OBS_002 — Session Expiration After Inactivity

**Module:** Session Management  
**Result:** Positive Security Observation

**Observation:**

After a prolonged period of inactivity, the application automatically logged out the user.

**Security Relevance:**

Automatic session expiration helps reduce the risk of unauthorized access through unattended authenticated sessions.

---

### SEC_OBS_003 — Protected Page Access After Logout

**Module:** Session Management  
**Result:** Positive Security Observation

**Observation:**

After logging out, pressing the browser's Back button did not restore access to the Products page.

The application displayed:

"Epic sadface: You can only access '/inventory.html' when you are logged in."

**Security Relevance:**

The application checks authentication before allowing access to protected resources.

---

### SEC_OBS_004 — Prevention of Unauthenticated Direct URL Access

**Module:** Access Control  
**Result:** Positive Security Observation

**Observation:**

When an unauthenticated user attempted to access `/inventory.html` directly, the application denied access.

**Security Relevance:**

Protected pages should not be accessible without valid authentication.

---

### SEC_OBS_005 — No Sensitive Technical Information in Login Errors

**Module:** Error Handling  
**Result:** Positive Security Observation

**Observation:**

Invalid login attempts produced a user-friendly error message without exposing database details, SQL queries, server paths or technical stack traces.

**Security Relevance:**

Avoiding sensitive technical information in error messages reduces unnecessary information disclosure.

---

## Security Testing Limitations

- Rate limiting or temporary login restrictions were not observed during repeated failed login attempts.
- Password recovery functionality is unavailable in SauceDemo, so password-reset security could not be assessed.
- These observations cover only the specific scenarios tested and do not establish the overall security of the application.

## Conclusion

The tested application demonstrated several positive security behaviours, including generic authentication error messages, automatic session expiration, authentication enforcement on protected pages and limited technical information disclosure through login errors.

Further security testing would be required to assess the application's overall security posture.