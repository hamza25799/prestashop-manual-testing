<div align="center">

# 🔷 PrestaShop Demo — Manual Testing

**Manual test cases, execution results and bug reports for the PrestaShop demo storefront**

![Testing](.github/emblems/testing.svg)
![Target](.github/emblems/target.svg)
![Status](.github/emblems/status.svg)
![License](.github/emblems/license.svg)

</div>

---

## 🔷 Overview

This repository documents manual functional testing of the public PrestaShop demo storefront:
<https://demo.prestashop.com/#/en/front>

It contains the test cases, the real result of each execution, evidence (screenshots) and a bug
report for every failure.

## 🔷 Repository structure

| 🔹 Path | Content |
|---------|---------|
| [`test-cases/front-office-test-plan.md`](test-cases/front-office-test-plan.md) | 10 test cases with steps, expected results and the execution status |
| [`bug-reports/BUG-TEMPLATE.md`](bug-reports/BUG-TEMPLATE.md) | Template used to report each defect found |
| [`screenshots/`](screenshots) | Evidence for each executed test case |

## 🔷 Test approach

| 🔹 Item | Detail |
|---------|--------|
| Type | Manual functional testing (black-box) |
| Scope | Front office: browsing, search, cart, checkout, account |
| Environment | PrestaShop public demo, desktop and mobile browsers |
| Status values | `Not executed`, `Passed`, `Failed`, `Blocked` |
| Rule | A status is only changed after the test case has actually been run |

## 🔷 Execution summary

| 🔹 Status | Count |
|-----------|:-----:|
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not executed | 10 |

> 🔵 This table is updated after each test session.

## 🔷 License

Released under the [MIT License](LICENSE).
