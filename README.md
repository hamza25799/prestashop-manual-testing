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

Hands-on **manual functional testing** of the public PrestaShop demo storefront
(<https://demo.prestashop.com/#/en/front>), written the way a QA engineer would deliver it to a team:
documented test cases, evidence for every execution, and a structured bug report for every defect.

**Objective:** check that the main customer journey of an e-commerce site (browse, search, cart,
account, checkout) behaves as expected, and report any deviation clearly enough for a developer to
reproduce it.

## 🔷 Scope

| 🔹 In scope | 🔹 Out of scope |
|-------------|-----------------|
| Front office (customer-facing storefront) | Back office / administration |
| Browsing, search, product pages | Performance and load testing |
| Cart and checkout as a guest | Security testing |
| Account registration, login, logout | Real payment processing (demo only) |

## 🔷 Test approach

| 🔹 Item | Detail |
|---------|--------|
| Type | Manual, black-box, functional testing |
| Design techniques | Equivalence partitioning and boundary values on input fields; positive and negative scenarios |
| Environment | PrestaShop public demo, desktop browser (mobile browser to be added) |
| Test data | Test accounts and fictitious customer details only |
| Defect reporting | One report per bug, using [`BUG-TEMPLATE.md`](bug-reports/BUG-TEMPLATE.md), with severity, priority and screenshot |
| Status values | `Not executed`, `Passed`, `Failed`, `Blocked` |
| Rule | A status changes only after the test case has actually been run, with evidence |

## 🔷 Repository structure

| 🔹 Path | Content |
|---------|---------|
| [`test-cases/front-office-test-plan.md`](test-cases/front-office-test-plan.md) | 10 test cases with preconditions, steps, expected results and execution status |
| [`bug-reports/`](bug-reports) | Bug report template and the reports for any defect found |
| [`screenshots/`](screenshots) | Evidence for each executed test case |

## 🔷 Execution summary

**Progress:** 0 of 10 test cases executed (0 %)

| 🔹 Status | Count | Share |
|-----------|:-----:|:-----:|
| ✅ Passed | 0 | 0 % |
| ❌ Failed | 0 | 0 % |
| ⛔ Blocked | 0 | 0 % |
| ⏳ Not executed | 10 | 100 % |
| **Total planned** | **10** | **100 %** |

| 🔹 Defects found | Critical | High | Medium | Low |
|------------------|:--------:|:----:|:------:|:---:|
| Open | 0 | 0 | 0 | 0 |

**Last updated:** not yet executed

> 🔵 This section is updated after every test session, so the numbers always match the test plan.

## 🔷 License

Released under the [MIT License](LICENSE).
