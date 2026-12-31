# BugTrack – Manual Software Testing & Defect Management

## Project Overview

BugTrack is a manual software testing project focused on evaluating the functionality and selected security behaviours of the SauceDemo web application.

The project demonstrates practical QA activities, including test case design, test execution, defect documentation, regression planning and security testing.

## Application Under Test

- **Application:** SauceDemo
- **URL:** https://www.saucedemo.com/
- **Browser:** Brave Browser
- **Operating System:** Windows 11
- **Testing Approach:** Manual Testing

## Modules Tested

1. Login
2. Products
3. Shopping Cart
4. Checkout
5. Order Completion

## Testing Activities

- Functional testing
- Positive and negative testing
- Test case design and execution
- Defect reporting and management
- Regression testing checklist preparation
- Security testing
- Test evidence documentation

## Functional Testing Results

| Metric | Result |
|---|---:|
| Total Test Cases | 26 |
| Passed | 26 |
| Failed | 0 |
| Pass Rate | 100% |

No confirmed functional defects were identified during testing.

## Security Testing

Selected security scenarios included:

- Generic authentication error messages
- Session timeout
- Access after logout
- Direct URL access without authentication
- Sensitive information exposure in error messages
- Rate-limiting assessment

Password recovery was unavailable in the application. Rate limiting was not observed during testing.

## Tools Used

- Microsoft Excel
- Visual Studio Code
- Git
- GitHub
- Brave Browser

## Repository Structure

```text
BugTrack-Manual-Testing-Project/
├── Documentation/
├── Test_Cases/
├── Test_Execution/
├── Bug_Reports/
├── Regression_Testing/
├── Security_Testing/
└── Evidence/
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Writing structured manual test cases.
- Executing positive and negative test scenarios.
- Recording actual and expected results.
- Understanding defect severity and priority.
- Preparing regression testing scenarios.
- Performing basic security testing.
- Maintaining QA documentation and test evidence.

## Conclusion

BugTrack demonstrates my understanding of manual software testing processes and my ability to document and evaluate application behaviour using structured QA practices.
