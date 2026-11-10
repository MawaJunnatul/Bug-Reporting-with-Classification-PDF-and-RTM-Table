# Bug Reporting with Classification and Requirement Traceability Matrix (RTM)

Two QA documentation samples that show how I report bugs and trace requirements
to test cases. Both are based on the **Registration** module of a public practice
website: [Tricentis Demo Web Shop](https://demowebshop.tricentis.com/).

## What is in this repository

| Document | What it shows |
|---|---|
| [Bug Reporting (PDF)] | Professional bug reports with severity, priority and bug type classification |
| [QA - RTM (PDF)]| A Requirement Traceability Matrix linking requirements to test cases |

> **Tip:** read the RTM first. It shows the requirements and test cases, and the
> bug reports then refer back to those test case IDs.

## 1. Bug Reporting with Classification

Each bug report is written so a developer can understand and reproduce the issue
without asking questions.

**Each report includes:**
- Bug ID and a clear, specific title
- Linked test case ID (for traceability)
- Module
- **Severity** (how serious the impact is)
- **Priority** (how urgent the fix is)
- **Bug type** (for example Backend, UI, Functional, Security)
- Summary
- Steps to reproduce
- [Expected result, actual result, environment, evidence: add whatever your PDF has]

**Example from the document: BUG-001**

| Field | Value |
|---|---|
| Title | Application crashes on script tag input in the registration form |
| Linked test case | TC_REG_NEG_08 |
| Module | Registration |
| Severity | Critical |
| Priority | P0 - Blocker |
| Bug type | Backend - Security vulnerability |
| Summary | The server returns an internal error when HTML/JavaScript tags are entered in the Last Name field, which points to missing input sanitization |

[Number of bugs in the document, e.g. "The PDF contains X bug reports across different severities."]

## 2. Requirement Traceability Matrix (RTM)

An RTM connects every requirement to the test cases that cover it. This proves
that nothing was forgotten and shows quickly where testing is missing.

**Columns in the table:**

| Column | Meaning |
|---|---|
| Req ID | Unique ID of the requirement (REQ-001, REQ-002, ...) |
| Requirement description | What the system must do |
| Module | The area of the application |
| Test case IDs | The positive (POS) and negative (NEG) test cases that cover it |
| Coverage status | Covered or not covered |

**Example rows:**

| Req ID | Requirement | Test cases | Coverage |
|---|---|---|---|
| REQ-001 | User can create a new account with valid data | TC_REG_POS_01, 02, 03, 06 | Covered |
| REQ-002 | Email must be unique and in a valid format | TC_REG_POS_01, TC_REG_NEG_02, 03, 04 | Covered |
| REQ-003 | Password must meet minimum security requirements | TC_REG_POS_04, 06, TC_REG_NEG_05 | Covered |

## Skills shown

- Writing clear, reproducible bug reports
- Classifying defects by severity, priority and type
- Requirement traceability and test coverage tracking
- Positive and negative test case design
- Security-minded testing (input validation / XSS)
- Structured QA documentation

## About me

**Junnatul Mawa**, SQA Engineer with experience in manual testing, API testing
(Postman), bug reporting and test documentation.
