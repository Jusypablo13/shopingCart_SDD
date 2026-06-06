# SPEC — Application Vision

Module:       docs/vision
Owner:        product-owner
Dependencies: none
Dependents:   docs/architecture, docs/acceptance, src/shared/design-system, src/modules/productos, src/modules/carrito, src/modules/resumen
Version:      1.0

> RULE: Read this file before writing or modifying any code in this application.

---

## Responsibility

Define the business scope, core objectives, and target user experience for a single-page client-side Shopping Cart application.

## Dependencies

- None (this is the root specification that defines the application's purpose).

## State

The application maintains the following high-level user interface states:
- `activeView`: `"catalog" | "confirmation-modal"` (defines which main screen or modal is currently visible to the user).
- `isCartDrawerOpen`: boolean (defines whether the shopping cart panel is visibly expanded or hidden).

## Behavior

- **Initial Load**:
  - The application renders the product catalog grid with all available products.
  - The shopping cart drawer is closed (`isCartDrawerOpen` is `false`).
  - The confirmation modal is closed (`activeView` is `"catalog"`).
- **Open Cart Drawer**:
  - Clicking the cart icon in the header changes `isCartDrawerOpen` to `true`.
  - The cart panel slides in from the right edge of the viewport.
- **Close Cart Drawer**:
  - Clicking the close icon (`×`) inside the cart panel or clicking the overlay area changes `isCartDrawerOpen` to `false`.
  - The cart panel slides out of view.
- **Trigger Order Confirmation**:
  - Clicking the confirm button in the order summary module changes `activeView` to `"confirmation-modal"` if the cart has items.
  - The confirmation modal overlays the screen, disabling interactions with the catalog and cart.
- **Dismiss Order Confirmation**:
  - Clicking the close button inside the confirmation modal resets the cart, changes `activeView` to `"catalog"`, and resets `isCartDrawerOpen` to `false`.

## User Experience

- **Single Page Layout**: The application fits entirely on a single screen without browser page reloads. It contains a sticky header (containing title and cart badge), a main content area (hosting the product catalog grid), a collapsible side cart drawer, and a checkout summary component.
- **Responsive Adaptability**:
  - **Mobile (< 768px)**: The product grid is a 1-column layout. The cart drawer, when opened, occupies 100% of the viewport width.
  - **Tablet (768px to 1023px)**: The product grid is a 2-column layout. The cart drawer, when opened, occupies 50% of the viewport width with a dark translucent backdrop behind it.
  - **Desktop (>= 1024px)**: The product grid is a 3-column layout. The cart drawer occupies 400px of the screen width on the right edge.
- **Micro-interactions**: Interactive elements (buttons, inputs, cart items) feature smooth transitions (0.2s duration) on hover and focus to feel premium and responsive.

## Does NOT do

- **No User Accounts**: Does not support login, registration, profiles, or user-specific preferences.
- **No Persistence beyond Browser**: Does not save cart data on a database or sync across different devices or browsers.
- **No Real Payments**: Does not integrate with Stripe, PayPal, or any payment gateway; confirmation is strictly a simulated frontend flow.
