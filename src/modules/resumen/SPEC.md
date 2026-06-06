# SPEC — Module: Resumen (Order Summary)

Module:       src/modules/resumen
Owner:        developer-agent
Dependencies: src/shared/design-system/SPEC.md, src/modules/carrito/SPEC.md
Dependents:   docs/acceptance.SPEC.md
Version:      1.0

> RULE: Read this file before writing or modifying any code in this module.

---

## Responsibility

Compute and display the order breakdown (subtotal, stacking discounts, taxes, and final total), validate and process promotional codes, handle checkout confirmations, and trigger order success modals.

## Dependencies

- [src/shared/design-system/SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/src/shared/design-system/SPEC.md) (uses coloring, shadow, and layouts variables).
- [src/modules/carrito/SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/src/modules/carrito/SPEC.md) (supplies cart state updates for item price and quantity).

## State

The summary module calculates and holds the following dynamic pricing state variables:
- `activePromoCode`: `string | null` (stores the currently applied promo code, e.g. `"SAVE10"` or `"FREE5"`, defaults to `null`).
- `promoError`: `string | null` (stores the verification warning text when an invalid code is entered, defaults to `null`).
- `subtotal`: number (accumulated sum of price * quantity for all cart items).
- `discount`: number (total dollar discount applied via automatic and promo rules, defaults to `0.00`).
- `tax`: number (sales tax calculated at a flat rate of 16% on the discounted subtotal).
- `total`: number (net final payment value: `subtotal - discount + tax`).

## Behavior

- **Cart Update Synchronization**:
  - The module listens for `cart:update` on the global `window` object.
  - On update, it extracts the `cart` array:
    - **If empty (`cart.length == 0`)**:
      - Reset `activePromoCode` to `null`.
      - Set `subtotal`, `discount`, `tax`, and `total` to `0.00`.
      - Enable the promo input field and reset its text.
      - Add the `disabled` attribute to the order confirmation button.
      - Re-render the summary details showing `$0.00` values.
    - **If not empty (`cart.length > 0`)**:
      - Remove the `disabled` attribute from the order confirmation button.
      - Execute the pricing calculation formula.
- **Pricing Calculation Rules**:
  - **Subtotal Calculation**: `subtotal = Sum(item.price * item.quantity)` for all items in the cart.
  - **Discount Calculation**:
    - **Automatic Volume Discount**: If `subtotal > 100.00`, a 5% discount rate (`0.05`) applies automatically. Otherwise, `0.00` applies.
    - **Promo Discount**:
      - **Code `SAVE10`**: Provides a 10% discount rate (`0.10`) on the subtotal.
        - Stacking rule: Stacks additively with the automatic discount. If subtotal > $100, total discount rate is `0.05 + 0.10 = 0.15` (15%). If subtotal <= $100, total discount rate is `0.10` (10%).
        - `discount = subtotal * totalDiscountRate`.
      - **Code `FREE5`**: Provides a flat `$5.00` discount.
        - Stacking rule: Calculate the automatic 5% discount first, then add `$5.00` flat.
        - `discount = (subtotal * autoDiscountRate) + 5.00`.
        - Boundary cap: The discount cannot exceed the subtotal. If `discount > subtotal`, force `discount = subtotal`.
      - **No Code/Invalid Code**: `discount = subtotal * autoDiscountRate`.
  - **Tax Calculation**: Tax is 16% of the discounted subtotal:
    - `tax = (subtotal - discount) * 0.16`.
  - **Total Calculation**:
    - `total = subtotal - discount + tax`.
  - Re-render all total nodes in the DOM, formatting as USD currency (e.g. `$1,000.00`).
- **Promo Code Validation**:
  - Entering a code and clicking "Apply" (`#promo-apply-btn`):
    1. Read input string, trim spacing, convert to uppercase.
    2. If value matches `"SAVE10"` or `"FREE5"`:
       - Set `activePromoCode` to the code.
       - Set `promoError` to `null`.
       - Render the updated pricing calculations.
       - Set the input element to read-only and disable it.
       - Change the apply button's text to "Remove" and add class `promo__btn--remove`.
    3. If value is anything else:
       - Set `promoError` to `"Invalid promo code"`.
       - Render the warning message in `#promo-error`.
  - Clicking "Remove" (`.promo__btn--remove`):
    1. Set `activePromoCode` to `null`.
    2. Set `promoError` to `null`.
    3. Clear the text input and enable it.
    4. Change button text back to "Apply" and change class to `promo__btn--apply`.
    5. Re-run pricing calculations and re-render.
- **Confirm Checkout Process**:
  - Clicking "Confirm Order" (`#confirm-btn`):
    1. If `cart.length == 0`, ignore the click and exit.
    2. Generate a random receipt identifier: `"ORD-"` + the current Epoch timestamp in milliseconds.
    3. Display the modal overlay element (`#confirmation-modal-overlay`) by adding the active CSS class `modal-overlay--open`.
    4. Populate the modal elements:
       - Insert the generated receipt identifier into `#modal-order-id`.
       - Loop through the cart items and populate `#modal-items-list` with list rows containing item names, quantities, and item subtotals.
       - Populate `#modal-subtotal`, `#modal-discount`, `#modal-tax`, and `#modal-total` with the matching summary values.
- **Modal Close and State Reset**:
  - Clicking the modal dismissal button (`#modal-close-btn`):
    1. Remove the active class `modal-overlay--open` from `#confirmation-modal-overlay` to hide the modal.
    2. Dispatch the custom event `cart:clear` on `window` to trigger the cart emptying flow.
    3. Reset `activePromoCode` to `null`, clear the promo input text field, and reset the promo button class to `promo__btn--apply` and text to "Apply".

## HTML Structure

```html
<!-- Order Summary Section -->
<section class="resumen-section" id="resumen-root">
  <h2 class="resumen__title">Order Summary</h2>
  
  <div class="resumen__breakdown">
    <div class="resumen-row">
      <span class="resumen-row__label">Subtotal</span>
      <span class="resumen-row__value" id="summary-subtotal">$0.00</span>
    </div>
    <div class="resumen-row resumen-row--discount">
      <span class="resumen-row__label">Discount</span>
      <span class="resumen-row__value" id="summary-discount">-$0.00</span>
    </div>
    <div class="resumen-row">
      <span class="resumen-row__label">Tax (16%)</span>
      <span class="resumen-row__value" id="summary-tax">$0.00</span>
    </div>
    <div class="resumen-row resumen-row--total">
      <span class="resumen-row__label">Total</span>
      <span class="resumen-row__value" id="summary-total">$0.00</span>
    </div>
  </div>

  <!-- Promo Code Container -->
  <div class="promo-code-container">
    <div class="promo-code__input-row">
      <input type="text" id="promo-input" placeholder="Promo code" />
      <button id="promo-apply-btn" class="promo__btn promo__btn--apply">Apply</button>
    </div>
    <p id="promo-error" class="promo-error-msg"></p>
  </div>

  <button class="confirm-btn" id="confirm-btn" disabled>Confirm Order</button>
</section>

<!-- Confirmation Modal Overlay (Lives at body root level, hidden by default) -->
<div class="modal-overlay" id="confirmation-modal-overlay">
  <div class="confirmation-modal" id="confirmation-modal">
    <h3 class="confirmation-modal__title">Order Confirmed!</h3>
    <p class="confirmation-modal__subtitle">Thank you for your purchase. Your order details are below.</p>
    <p class="confirmation-modal__order-id">Order ID: <span id="modal-order-id"></span></p>
    
    <div class="confirmation-modal__receipt">
      <ul class="modal-items-list" id="modal-items-list">
        <!-- Dynimically injected:
        <li class="modal-item">
          <span class="modal-item__name-qty">Mechanical Keyboard × 2</span>
          <span class="modal-item__price">$240.00</span>
        </li>
        -->
      </ul>
      <div class="modal-totals">
        <div class="modal-totals-row">Subtotal: <span id="modal-subtotal"></span></div>
        <div class="modal-totals-row modal-totals-row--discount">Discount: <span id="modal-discount"></span></div>
        <div class="modal-totals-row">Tax (16%): <span id="modal-tax"></span></div>
        <div class="modal-totals-row modal-totals-row--final">Total Paid: <span id="modal-total"></span></div>
      </div>
    </div>
    
    <button class="confirmation-modal__close-btn" id="modal-close-btn">Close and Clear Cart</button>
  </div>
</div>
```

## Does NOT do

- **No Multi-Coupon Stacking**: Only one promotional code can be active at a time (entering a new code when one is already active is prevented; the user must remove the old code first).
- **No Dynamic Shipping Calculations**: Shipping is set to free by default and is not factored into pricing models or summary rows.
- **No Receipt Print Hook**: Clicking confirmation does not trigger a browser print window (`window.print()`) or generate a PDF file download.
