# 🔷 Front Office Test Plan

**Target:** https://demo.prestashop.com/#/en/front
**Tester:** hamza25799
**Status legend:** `Not executed` · `Passed` · `Failed` · `Blocked`

> 🔵 Update **Actual result**, **Status**, **Date** and the evidence link only after running the test case.

---

## 🔷 Summary

| 🔹 ID | Title | Status |
|:-----:|-------|:------:|
| TC-01 | Homepage loads correctly | Not executed |
| TC-02 | Browse a product category | Not executed |
| TC-03 | Search for a product | Not executed |
| TC-04 | View product details | Not executed |
| TC-05 | Add a product to the cart | Not executed |
| TC-06 | Update quantity in the cart | Not executed |
| TC-07 | Remove a product from the cart | Not executed |
| TC-08 | Register a new customer account | Not executed |
| TC-09 | Log in and log out | Not executed |
| TC-10 | Complete checkout as a guest | Not executed |

---

## 🔷 Test cases

### 🔹 TC-01 — Homepage loads correctly
- **Precondition:** None
- **Steps:**
  1. Open the demo front office URL.
  2. Wait for the page to finish loading.
- **Expected:** The homepage shows the header, main menu, search bar, cart icon, featured products and footer with no broken images or errors.
- **Actual result:** _to be filled after execution_
- **Status:** Not executed · **Date:** — · **Evidence:** —

### 🔹 TC-02 — Browse a product category
- **Precondition:** On the homepage
- **Steps:**
  1. Click a category in the main menu.
  2. Check the product list.
- **Expected:** The category page opens with its title and a list of products showing name, image and price.
- **Actual result:** _to be filled after execution_
- **Status:** Not executed · **Date:** — · **Evidence:** —

### 🔹 TC-03 — Search for a product
- **Precondition:** On the homepage
- **Steps:**
  1. Type a product name in the search bar.
  2. Press Enter.
- **Expected:** The results page lists products matching the search term. A term with no match shows a clear "no results" message.
- **Actual result:** _to be filled after execution_
- **Status:** Not executed · **Date:** — · **Evidence:** —

### 🔹 TC-04 — View product details
- **Precondition:** A product list is displayed
- **Steps:**
  1. Click a product.
  2. Check name, price, description, images and available options.
- **Expected:** The product page shows complete and consistent information, with working image gallery and option selectors.
- **Actual result:** _to be filled after execution_
- **Status:** Not executed · **Date:** — · **Evidence:** —

### 🔹 TC-05 — Add a product to the cart
- **Precondition:** On a product page
- **Steps:**
  1. Select the required options, if any.
  2. Click **Add to cart**.
- **Expected:** A confirmation appears and the cart counter increases. The cart contains the right product, option and price.
- **Actual result:** _to be filled after execution_
- **Status:** Not executed · **Date:** — · **Evidence:** —

### 🔹 TC-06 — Update quantity in the cart
- **Precondition:** The cart contains at least one product
- **Steps:**
  1. Open the cart.
  2. Increase the quantity, then decrease it.
- **Expected:** The line total and the cart total update correctly after each change.
- **Actual result:** _to be filled after execution_
- **Status:** Not executed · **Date:** — · **Evidence:** —

### 🔹 TC-07 — Remove a product from the cart
- **Precondition:** The cart contains at least one product
- **Steps:**
  1. Open the cart.
  2. Click the delete icon on a line.
- **Expected:** The product disappears, the totals update and the cart counter decreases. An empty cart shows an empty-cart message.
- **Actual result:** _to be filled after execution_
- **Status:** Not executed · **Date:** — · **Evidence:** —

### 🔹 TC-08 — Register a new customer account
- **Precondition:** Logged out
- **Steps:**
  1. Click **Sign in**, then **No account? Create one here**.
  2. Fill in the required fields and accept the terms.
  3. Submit the form.
- **Expected:** The account is created and the user is logged in. Invalid or missing fields show clear validation messages.
- **Actual result:** _to be filled after execution_
- **Status:** Not executed · **Date:** — · **Evidence:** —

### 🔹 TC-09 — Log in and log out
- **Precondition:** A customer account exists
- **Steps:**
  1. Log in with valid credentials.
  2. Log out.
  3. Try to log in with a wrong password.
- **Expected:** Valid login opens the account, logout returns to a logged-out state, and a wrong password shows an error without logging in.
- **Actual result:** _to be filled after execution_
- **Status:** Not executed · **Date:** — · **Evidence:** —

### 🔹 TC-10 — Complete checkout as a guest
- **Precondition:** The cart contains at least one product
- **Steps:**
  1. Proceed to checkout.
  2. Fill in personal information, address, shipping method and payment method.
  3. Confirm the order.
- **Expected:** Each step validates its fields, and the order confirmation page shows the order summary.
- **Actual result:** _to be filled after execution_
- **Status:** Not executed · **Date:** — · **Evidence:** —
