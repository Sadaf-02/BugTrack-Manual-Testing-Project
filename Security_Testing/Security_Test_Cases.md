# Security Test Cases

## Project: BugTrack – Manual Software Testing & Defect Management

**Application Under Test:** SauceDemo  
**URL:** https://www.saucedemo.com/  
**Browser:** Brave Browser  
**Operating System:** Windows 11

| Test ID | Module | Test Scenario | Expected Result | Status |
|---|---|---|---|---|
| SEC_TEST_001 | Login | Verify generic error messages for invalid credentials | Application should not reveal whether the username or password is incorrect. | Pass |
| SEC_TEST_002 | Login | Verify rate limiting after repeated failed login attempts | Application should restrict or slow down repeated failed login attempts. | Not Applicable |
| SEC_TEST_003 | Session Management | Verify session expiration after prolonged inactivity | Session should expire and protected pages should require login. | Not Run |
| SEC_TEST_004 | Session Management | Verify protected page access after logout | User should not regain access to protected content after logout. | Not Run |
| SEC_TEST_005 | Access Control | Verify unauthenticated access to protected pages | Application should prevent access to protected pages without authentication. | Not Run |
| SEC_TEST_006 | Password Recovery | Verify password-reset link expiration | Expired reset links should be rejected. | Not Applicable |
| SEC_TEST_007 | Error Handling | Verify sensitive information is not exposed in error messages | Error messages should not expose database details, SQL queries, server paths or other sensitive technical information. | Not Run |

## Detailed Security Observations

### SEC_TEST_002 — Rate Limiting

**Observation:** Repeated failed login attempts did not produce an observable rate-limiting mechanism or temporary login restriction during testing.

**Status:** Not Applicable

**Remarks:** No rate-limiting or temporary login restriction was observed during testing. This does not establish that all possible rate-limiting mechanisms are absent.

### SEC_TEST_006 — Password Recovery

**Observation:** SauceDemo does not provide a password-recovery feature.

**Status:** Not Applicable

**Remarks:** Password-reset link expiration could not be tested because password recovery functionality is unavailable.

## Testing Notes

- **Pass:** Actual behaviour matches the expected result.
- **Fail:** Actual behaviour does not match the expected result.
- **Not Run:** Test has not yet been executed.
- **Not Applicable:** The feature or functionality is unavailable or cannot be tested in the application.

**Important:** Only record results supported by actual testing. Not Applicable must not be treated as Pass.