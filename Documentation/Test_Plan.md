# Test Plan

## Project: BugTrack – Manual Software Testing & Defect Management

### 1. Test Plan Objective

The objective of this test plan is to define the testing approach, scope, resources and activities involved in evaluating the SauceDemo web application.

The testing process aims to verify application functionality, identify potential defects and assess selected security behaviours.

### 2. Scope of Testing

**In Scope:**

- User login and authentication.
- Product listing and sorting.
- Adding and removing products from the shopping cart.
- Cart details and quantity.
- Checkout form validation.
- Order completion and confirmation.
- Selected security checks involving authentication, sessions and access control.

**Out of Scope:**

- Payment gateway integration with real financial transactions.
- Actual shipping and delivery.
- Performance and load testing.
- Automated testing.
- Password recovery, as the feature is unavailable in the application.

### 3. Testing Approach

Testing will be performed manually using predefined test cases.

The following approaches will be used:

- **Positive Testing:** Verify application behaviour with valid inputs.
- **Negative Testing:** Verify application behaviour with invalid or missing inputs.
- **Functional Testing:** Check whether application features work as expected.
- **Security Testing:** Examine selected authentication, session management and access-control behaviours.
- **Regression Planning:** Identify important scenarios for retesting after application changes.

### 4. Test Environment

| Component | Details |
|---|---|
| Application | SauceDemo |
| URL | https://www.saucedemo.com/ |
| Browser | Brave Browser |
| Operating System | Windows 11 |
| Testing Type | Manual Testing |

### 5. Entry Criteria

Testing can begin when:

- The application is accessible.
- The required test environment is available.
- Test scenarios and test cases have been prepared.
- Valid and invalid test credentials are available.

### 6. Exit Criteria

Testing can be considered complete when:

- All planned functional test cases have been executed.
- Test execution results have been documented.
- Identified defects have been recorded.
- Relevant security observations have been documented.
- Testing documentation has been reviewed.

### 7. Defect Management

Any unexpected application behaviour will be documented as a potential defect.

Defects will be recorded with relevant details, including:

- Defect ID
- Test Case ID
- Defect Title
- Description
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity
- Priority
- Status

No confirmed functional defects were identified during the executed functional testing.

### 8. Risks and Limitations

- Testing is limited to the functionality available in the demo application.
- Third-party integrations and real payment processing are not covered.
- Password recovery functionality is unavailable.
- Rate limiting was not observed during the tested login attempts.
- Security testing covers selected scenarios and is not a comprehensive security audit.
- Testing was performed manually and may not cover every possible input or application state.

### 9. Deliverables

The following testing deliverables are maintained:

1. Project Overview
2. Test Plan
3. Functional Test Cases
4. Test Execution Records
5. Defect Report
6. Regression Testing Checklist
7. Security Test Cases
8. Security Observations
9. Test Summary Report
10. Test Evidence

### 10. Conclusion

This test plan establishes the approach used to evaluate SauceDemo through manual functional and selected security testing. It provides a structured framework for test execution, result documentation and future regression testing.