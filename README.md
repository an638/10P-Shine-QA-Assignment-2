# Assignment No. 2 – Test Plan and Test Cases
**Project:** Online Book Store System
**Author:** Muhammad Anas
**Program:** 10Pearls Shine Internship – QA Manual + Automation
**Tool used:** Testworthy (test case management and execution)

## Overview
This repository contains the test plan, test cases, and test execution results for the Online Book Store System. The system covers user registration, login and logout, browsing and searching books, viewing book details and availability, shopping cart management, checkout, and order confirmation.

## Repository Contents
| File | Description |
|------|-------------|
| `Assignment_2_Test_Plan.docx` | High-level test plan (introduction, scope, objectives, environment, testing types, entry/exit criteria, risks and assumptions, deliverables, execution approach) |
| `test_cases_export.csv` | All 32 test cases with ID, suite, section, scenario, preconditions, steps, expected result, priority, test type and status |
| `test_execution_results.csv` | Execution results of Test Run 01 (Run ID 2052), converted from the Testworthy results data |
| `report-302.pdf` | Test Run Summary Report downloaded from Testworthy |

## Test Suites
1. User Authentication (TC-1 to TC-6)
2. Book Catalog (TC-7 to TC-11)
3. Book Search (TC-12 to TC-15)
4. Shopping Cart (TC-16 to TC-20)
5. Checkout & Orders (TC-21 to TC-26)
6. Negative Testing (TC-27 to TC-32)

## Test Case Classification
Each test case is labelled as one or more of: **Smoke**, **Regression**, **Negative**, **Automation Candidate** (see the `Test Type` column in `test_cases_export.csv`).

## Execution Summary (Test Run 01)
| Total | Passed | Failed | Blocked |
|-------|--------|--------|---------|
| 32 | 23 | 1 | 8 |

- **Failed:** TC-11 – Verify unavailable book status
- **Blocked:** TC-21 to TC-26 (checkout and order flow), TC-31 and TC-32

## Notes
- Testworthy did not offer a direct test case export option in my account, so `test_cases_export.csv` was prepared from the test cases and the Testworthy test run results.
- `test_execution_results.csv` was converted from the Testworthy test run results (JSON).
