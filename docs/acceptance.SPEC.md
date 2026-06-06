# SPEC — Acceptance Criteria and Definition of Done

Module:       docs/acceptance
Owner:        qa-lead
Dependencies: docs/vision.SPEC.md, docs/architecture.SPEC.md, src/shared/design-system/SPEC.md, src/modules/productos/SPEC.md, src/modules/carrito/SPEC.md, src/modules/resumen/SPEC.md
Dependents:   none
Version:      1.0

> RULE: Read this file before writing or modifying any code in this application.

---

## Responsibility

Define the QA test cases, browser test conditions, and manual verification scripts required to achieve the Definition of Done (DoD) for the shopping cart application.

## Dependencies

- [docs/vision.SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/docs/vision.SPEC.md) (verifies overall user experience flow).
- [docs/architecture.SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/docs/architecture.SPEC.md) (verifies state boundary logic and events).
- [src/shared/design-system/SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/src/shared/design-system/SPEC.md) (verifies CSS styles and responsiveness).
- [src/modules/productos/SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/src/modules/productos/SPEC.md) (verifies product rendering and selection).
- [src/modules/carrito/SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/src/modules/carrito/SPEC.md) (verifies cart state changes and limits).
- [src/modules/resumen/SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/src/modules/resumen/SPEC.md) (verifies pricing and order confirmation).

## State

The acceptance process tracks the following completion variables:
- `automatedTestsPassed`: boolean (true if all simulated assertions evaluate correctly).
- `manualVerificationDone`: boolean (true if all manual test scenarios are executed with no errors).
- `definitionOfDoneMet`: boolean (true if both of the above are true).

## Behavior

- **Test Case 1: Initial Load & Rendering**
  - GIVEN the page is loaded for the first time
  - THEN 6 products are rendered in a responsive grid.
  - AND the cart drawer is closed.
  - AND the cart item count badge in the header shows "0".
  - AND the cart drawer displays the empty state message.
  - AND the checkout confirmation button in the summary is disabled.
- **Test Case 2: Stock Allocation & Cart Addition**
  - GIVEN Product A has a stock level of 5
  - WHEN the user clicks "Add to Cart" on Product A
  - THEN the cart item count badge in the header increases to "1".
  - AND Product A appears in the cart drawer with quantity "1".
  - AND Product A's stock level displays "Available: 4" (decrementing in the catalog card).
- **Test Case 3: Cart Limits & Out of Stock**
  - GIVEN Product A has a stock level of 5
  - WHEN the user clicks "Add to Cart" 5 times
  - THEN the quantity in the cart is "5".
  - AND the catalog card button for Product A changes to "Out of Stock" and is disabled.
  - AND the user cannot add any more units of Product A.
- **Test Case 4: Cart Item Modifiers (Increment/Decrement)**
  - GIVEN Product A is in the cart with quantity "3"
  - WHEN the user clicks the `+` button on the cart row
  - THEN the quantity increases to "4".
  - WHEN the user clicks the `-` button on the cart row
  - THEN the quantity decreases to "3".
  - WHEN the user clicks the `-` button until quantity becomes "0"
  - THEN the item is removed from the cart drawer.
- **Test Case 5: Direct Quantity Input & Validation**
  - GIVEN Product A is in the cart (stock limit of 5)
  - WHEN the user types "10" in the quantity input field and blurs (clicks away)
  - THEN the quantity field is sanitized and capped at "5".
  - WHEN the user types "-2" or "abc" in the quantity input field and blurs
  - THEN the quantity field is sanitized and reset to "1" (or removed if set to 0).
- **Test Case 6: Discount Logic & Stacking**
  - GIVEN the cart subtotal is $120.00
  - THEN an automatic volume discount of 5% ($6.00) is applied.
  - WHEN the user enters code `SAVE10` and clicks Apply
  - THEN an additional 10% promo discount is stacked additively (total 15% discount, or $18.00).
  - AND the summary displays Subtotal: $120.00, Discount: -$18.00, Tax (16% on $102.00): $16.32, and Total: $118.32.
- **Test Case 7: Cart Persistence on Reload**
  - GIVEN Product A is in the cart with quantity "2"
  - WHEN the user refreshes/reloads the browser page
  - THEN the cart drawer preserves Product A with quantity "2".
- **Test Case 8: Order Confirmation**
  - GIVEN the cart is not empty
  - WHEN the user clicks the "Confirm Order" button
  - THEN a confirmation modal appears summarizing items and final total.
  - WHEN the user clicks the close button on the modal
  - THEN the cart is emptied.
  - AND the localStorage is cleared.
  - AND the view returns to the catalog with cart item count "0" and all stock levels restored to initial levels.

## HTML Structure

Test runner elements are assigned specific semantic attributes for identification:
- Root application: `<main id="app-root" data-test-id="app">`
- Product Catalog section: `<section id="productos-section" data-test-id="catalog-module">`
- Cart Drawer panel: `<aside id="carrito-drawer" data-test-id="cart-module">`
- Order Summary panel: `<section id="resumen-section" data-test-id="summary-module">`
- Confirmation Modal dialog: `<div id="confirmation-modal" data-test-id="success-modal">`

## Does NOT do

- **No Automated CI Integration**: Does not require setting up Playwright/Cypress runner files inside the project structure.
- **No Performance Benchmarking**: Does not define page load speed or memory footprint acceptance ceilings.
- **No Visual Regression Tests**: Does not compare screenshots of the rendered page against layout designs.
