# Test Summary Report

## Project: BugTrack – Manual Software Testing & Defect Management

### 1. Project Overview

BugTrack is a manual software testing project focused on evaluating the functionality, usability and selected security behaviours of the SauceDemo web application.

### 2. Application Under Test

- **Application:** SauceDemo
- **URL:** https://www.saucedemo.com/
- **Browser:** Brave Browser
- **Operating System:** Windows 11
- **Testing Type:** Manual Functional Testing and Security Testing

### 3. Testing Scope

The following modules were covered:

1. Login
2. Products
3. Shopping Cart
4. Checkout
5. Order Completion

Security testing covered authentication, session management, access control and error handling.

### 4. Functional Testing Results

A total of 26 functional test cases were executed.

| Metric | Result |
|---|---:|
| Total Test Cases | 26 |
| Passed | 26 |
| Failed | 0 |
| Not Run | 0 |
| Pass Percentage | 100% |

### 5. Defect Summary

No confirmed functional defects were identified during the executed functional test cases.

### 6. Security Testing Summary

Security testing included:

- Generic error messages for invalid login credentials.
- Session expiration after inactivity.
- Protected page access after logout.
- Prevention of unauthenticated direct URL access.
- Sensitive information exposure through error messages.
- Rate-limiting assessment.
- Password recovery assessment.

Positive security behaviours were observed in the tested authentication and access-control scenarios.

Rate limiting was not observed during testing. Password recovery was unavailable in the application.

### 7. Regression Testing

A regression checklist containing eight important scenarios was prepared to support future regression testing after application changes.

The checklist is a planned set of tests and should not be interpreted as a separately executed regression test cycle.

### 8. Testing Limitations

- Testing was performed manually.
- Rate-limiting functionality was not observed.
- Password recovery was unavailable.
- Security testing was limited to the selected scenarios.
- No automated or load testing was performed.

### 9. Conclusion

The executed functional test cases passed successfully, with no confirmed functional defects identified.

The application demonstrated positive behaviours in the selected security scenarios. Further testing would be necessary to assess additional security requirements and application behaviour.

This project provided practical experience in test case design, test execution, defect documentation, regression planning and security testing.