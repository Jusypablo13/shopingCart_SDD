# SPEC — Architecture and Technical Rules

Module:       docs/architecture
Owner:        lead-architect
Dependencies: docs/vision.SPEC.md
Dependents:   docs/acceptance.SPEC.md, src/shared/design-system, src/modules/productos, src/modules/carrito, src/modules/resumen
Version:      1.0

> RULE: Read this file before writing or modifying any code in this application.

---

## Responsibility

Define the directory organization, global technical stack, component communication pattern, and state management rules to ensure decoupling.

## Dependencies

- [docs/vision.SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/docs/vision.SPEC.md) (provides the core module boundaries and user views).

## State

The global application state is stored in a namespace on the browser window object to enable decoupled communication:
```javascript
window.AppState = {
  products: Array<{ id: string, name: string, price: number, description: string, image: string, stock: number }>,
  cart: Array<{ productId: string, name: string, price: number, quantity: number }>,
  promoCode: string | null,
  ui: {
    isCartDrawerOpen: boolean,
    activeView: "catalog" | "confirmation-modal"
  }
}
```

## Behavior

- **Event-Driven Communication**:
  - Modules must not import or invoke each other's functions directly.
  - All synchronization happens using standard native `CustomEvent` instances dispatched on the `window` object.
  - Available global events:
    - `cart:add` (Payload: `{ productId: string }`) — Dispatched by `productos` when user adds a product to the cart.
    - `cart:update` (Payload: `{ cart: AppState['cart'] }`) — Dispatched by `carrito` whenever the cart items or quantities change.
    - `cart:clear` (No payload) — Dispatched by `resumen` when the order is successfully confirmed, signaling the cart to empty.
    - `promo:apply` (Payload: `{ code: string }`) — Dispatched by `resumen` to apply a promotional discount.
    - `promo:updated` (Payload: `{ discountPercent: number, discountAmount: number }`) — Dispatched by `resumen` to notify other modules of discount calculations.
- **State Synchronization Flow**:
  1. User clicks "Add to Cart" -> `productos` dispatches `cart:add`.
  2. `carrito` listens to `cart:add`, updates `window.AppState.cart` (checking stock boundaries), saves to `localStorage`, and dispatches `cart:update`.
  3. `resumen` listens to `cart:update`, calculates subtotals and discounts, updates summary elements in the DOM.
  4. Header cart badge listens to `cart:update` and updates the number badge.
- **Persistence Handling**:
  - The `carrito` module is solely responsible for reading from and writing to `localStorage`.
  - On application load, `carrito` reads `localStorage.getItem('carrito-state')` and updates `window.AppState.cart`, then fires `cart:update` to sync the UI.

## Technical Rules

- **Technology Stack**:
  - HTML: Vanilla HTML5 using semantic elements.
  - CSS: Vanilla CSS3 using custom properties (CSS variables) for design system tokens.
  - JS: Modern Vanilla ES6+ Javascript running natively in the browser.
- **Co-location Principle**:
  - Code modules must co-locate their specification, script, and style sheet files within their respective directory (e.g. `src/modules/productos/` contains `SPEC.md`, `index.js`, and `style.css`).
- **DOM Encapsulation**:
  - Script files should query selectors scoped within their own component root element (e.g. `document.querySelector('#productos-root').querySelectorAll('.product-card')`) to prevent styling or selector collisions.
- **Error Handling**:
  - All DOM operations must fail gracefully. If a query selector is not found, the script must throw a descriptive console warning rather than crashing the thread.

## Does NOT do

- **No Frameworks**: Does not use React, Angular, Vue, Svelte, Next.js, or Vite.
- **No Bundlers/Minifiers**: Does not use Webpack, Rollup, Vite, or ESBuild. File files must be standard `.html`, `.css`, and `.js` running directly in native chromium/webkit browsers.
- **No Third-Party State Libraries**: Does not use Redux, MobX, Zustand, or Recoil.
