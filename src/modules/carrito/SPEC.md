# SPEC — Module: Carrito (Cart Management)

Module:       src/modules/carrito
Owner:        developer-agent
Dependencies: src/shared/design-system/SPEC.md, src/modules/productos/SPEC.md
Dependents:   src/modules/resumen, docs/acceptance.SPEC.md
Version:      1.0

> RULE: Read this file before writing or modifying any code in this module.

---

## Responsibility

Manage the active shopping cart state, process adding and removing items, enforce product-specific stock limits, validate quantity inputs, and handle local storage persistence.

## Dependencies

- [src/shared/design-system/SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/src/shared/design-system/SPEC.md) (uses sizing, border, and visual transition tokens).
- [src/modules/productos/SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/src/modules/productos/SPEC.md) (references product list items, prices, and stock boundaries).

## State

The active cart items are stored in a reactive array under the following structure:
```typescript
type CartItem = {
  productId: string; // Must match the `id` of an existing Product in Productos state
  name: string;      // Cached product name for rendering
  price: number;     // Cached unit price for total calculations
  quantity: number;  // Active purchase count (integer: 1 <= quantity <= Product.stock)
}
```

The cart state resides in `window.AppState.cart` and is initialized from `localStorage`.

## Behavior

- **State Initialization**:
  - On application startup, the module reads `localStorage.getItem('carrito-state')`.
  - If data is found, it parses the JSON string into `window.AppState.cart`.
  - If no data is found, it sets `window.AppState.cart` to an empty array `[]`.
  - Immediately following initialization, it dispatches the `cart:update` event on the global `window` object with `{ cart: window.AppState.cart }`.
- **Handling Product Additions (`cart:add`)**:
  - The module listens for `cart:add` on `window`.
  - Upon receiving the event:
    1. Retrieve `productId` from `event.detail.productId`.
    2. Check the `Productos` module catalog state to find the matching product. If the product is not found or has initial `stock == 0`, ignore the event and exit.
    3. Look up if the product is already present in `window.AppState.cart`.
    4. **If not present**: Add a new item entry `{ productId, name, price, quantity: 1 }` to the cart array.
    5. **If present**: Check if current `quantity < product.stock`. If true, increment the item's `quantity` by 1. If false (limit reached), ignore the add action.
    6. Save updated cart state to `localStorage.setItem('carrito-state', JSON.stringify(cart))`.
    7. Dispatch the `cart:update` event.
- **Quantity Adjustments (Plus / Minus buttons)**:
  - **Clicking Plus (`+`)**:
    1. Identify target item via `data-product-id` on the item row.
    2. Look up the corresponding product in the catalog.
    3. If `quantity < product.stock`, increment `quantity` by 1.
    4. Save state and dispatch `cart:update`.
  - **Clicking Minus (`-`)**:
    1. Identify target item.
    2. Decrement `quantity` by 1.
    3. If `quantity` drops to 0, call the item removal flow.
    4. Save state and dispatch `cart:update`.
- **Direct Quantity Input Editing**:
  - User edits the numeric value in `<input type="number" class="cart-item__qty-input" />`.
  - **On input blur (focus out)**:
    1. Read the input value and convert to integer.
    2. If the value is `0` or less: Remove the item from `window.AppState.cart`.
    3. If the value is empty, invalid, or non-numeric: Reset the input value in the DOM and state to `1`.
    4. If the value exceeds the product's catalog `stock` limit: Force the quantity to the product's maximum `stock` level and update the DOM value.
    5. Save state and dispatch `cart:update`.
- **Remove Item Action**:
  - Clicking the "Remove" button (`.cart-item__remove-btn`):
    1. Delete the item row object from `window.AppState.cart`.
    2. Save state and dispatch `cart:update`.
- **Cart Empty View Trigger**:
  - If the cart array is empty:
    - Show `<div class="cart-empty-state">` containing an empty cart message and a "Browse Products" action button.
    - Hide the cart list and totals container.
    - Disable the checkout button in the order summary module.
  - If the cart array has items:
    - Hide the empty state.
    - Render the cart items list.
- **Cart Clearing (`cart:clear`)**:
  - The module listens for `cart:clear` on `window`.
  - On trigger, it resets `window.AppState.cart` to `[]`, deletes `localStorage.removeItem('carrito-state')`, and dispatches `cart:update`.

## HTML Structure

```html
<!-- Cart Drawer Panel -->
<aside class="cart-drawer" id="cart-drawer-root">
  <div class="cart-drawer__header">
    <h2 class="cart-drawer__title">Shopping Cart</h2>
    <button class="cart-drawer__close-btn" id="cart-close-btn">×</button>
  </div>
  
  <div class="cart-drawer__content" id="cart-content">
    
    <!-- Empty State View (Visible when cart has 0 items) -->
    <div class="cart-empty-state" id="cart-empty-view">
      <svg class="cart-empty-state__icon" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <circle cx="9" cy="21" r="1"></circle>
        <circle cx="20" cy="21" r="1"></circle>
        <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"></path>
      </svg>
      <p class="cart-empty-state__text">Your cart is empty</p>
      <button class="cart-empty-state__btn" id="cart-browse-btn">Browse Products</button>
    </div>

    <!-- Active Cart Items List (Visible when cart has >= 1 item) -->
    <ul class="cart-items-list" id="cart-items-list-view">
      
      <!-- Repeated Row Structure for each cart item -->
      <li class="cart-item" data-product-id="prod-1">
        <div class="cart-item__info">
          <span class="cart-item__name">Mechanical Keyboard</span>
          <span class="cart-item__price-unit">$120.00 each</span>
        </div>
        <div class="cart-item__actions">
          <div class="cart-item__qty-wrapper">
            <button class="cart-item__qty-btn cart-item__qty-btn--minus" id="qty-minus-prod-1">-</button>
            <input type="number" class="cart-item__qty-input" id="qty-input-prod-1" value="1" min="0" max="5" />
            <button class="cart-item__qty-btn cart-item__qty-btn--plus" id="qty-plus-prod-1">+</button>
          </div>
          <span class="cart-item__price-total" id="price-total-prod-1">$120.00</span>
          <button class="cart-item__remove-btn" id="remove-btn-prod-1">Remove</button>
        </div>
      </li>

    </ul>
  </div>
</aside>
```

## Does NOT do

- **No Multi-device Syncing**: Does not sync cart contents across different browsers or device terminals in real-time.
- **No Wishlist Feature**: Does not allow items to be marked "Save for Later" or kept in a secondary wishlist.
- **No Stock Reservation**: Items added to the cart are not reserved or locked out; stock limit validations are evaluated dynamically at checkout or catalog add time.
