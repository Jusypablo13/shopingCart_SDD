# SPEC — Module: Productos (Product Catalog)

Module:       src/modules/productos
Owner:        developer-agent
Dependencies: src/shared/design-system/SPEC.md
Dependents:   src/modules/carrito, docs/acceptance.SPEC.md
Version:      1.0

> RULE: Read this file before writing or modifying any code in this module.

---

## Responsibility

Display a responsive grid of fixed catalog items showing details, pricing, and dynamic stock levels, allowing users to select items and request adding them to the cart.

## Dependencies

- [src/shared/design-system/SPEC.md](file:///Users/josepablo13/Documents/José Pablo/TEC/Sexto_Semestre/shopingCart_SDD/src/shared/design-system/SPEC.md) (uses styling color, font, spacing, and border radius variables).

## State

The catalog manages a fixed set of products. The schema for a product is defined as:
```typescript
type Product = {
  id: string;          // Unique identifier format: "prod-1", "prod-2", etc.
  name: string;        // Product display title
  price: number;       // Product price in USD (decimal floating point)
  description: string; // Brief marketing description of the product
  image: string;       // URL string pointing to the product photo
  stock: number;       // Initial maximum stock quantity available (integer >= 0)
}
```

The module instantiates the following static array of exactly 6 products:
1. `prod-1`: "Mechanical Keyboard", Price `120.00`, Stock `5`, Image `https://images.unsplash.com/photo-1587829741301-dc798b83add3?w=500&auto=format&fit=crop`
2. `prod-2`: "Wireless Ergonomic Mouse", Price `85.00`, Stock `8`, Image `https://images.unsplash.com/photo-1615663245857-ac93bb7c39e7?w=500&auto=format&fit=crop`
3. `prod-3`: "Noise Cancelling Headphones", Price `199.99`, Stock `3`, Image `https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=500&auto=format&fit=crop`
4. `prod-4`: "Leather Laptop Sleeve", Price `45.00`, Stock `12`, Image `https://images.unsplash.com/photo-1544816155-12df9643f363?w=500&auto=format&fit=crop`
5. `prod-5`: "Stainless Steel Water Bottle", Price `30.00`, Stock `15`, Image `https://images.unsplash.com/photo-1602143407151-7111542de6e8?w=500&auto=format&fit=crop`
6. `prod-6`: "Minimalist Desk Pad", Price `35.00`, Stock `2`, Image `https://images.unsplash.com/photo-1585776245991-cf89dd7fc73a?w=500&auto=format&fit=crop`

## Behavior

- **Dynamic Catalog Render**:
  - The module reads the `products` array and creates a card container for each item.
  - The stock displayed on the product card is calculated dynamically as:
    `Available Stock = product.stock - (quantity of this product currently in the cart)`.
- **Add to Cart Action**:
  - When a user clicks the "Add to Cart" button of a product, the module dispatches a custom event named `cart:add` on the global `window` object.
  - The event payload in `detail` contains: `{ productId: string }`.
- **Catalog Re-rendering on Cart Changes**:
  - The module listens to the `cart:update` event on `window`.
  - When the event triggers, the module recalculates the `Available Stock` for each product card:
    - The stock status text updates to reflect the remaining available units.
    - If `Available Stock > 0`: The button remains/becomes enabled, showing text "Add to Cart".
    - If `Available Stock == 0` AND the product has `product.stock > 0`: The button is disabled (`disabled` attribute added) and shows text "Limit Reached" (indicating all stock is in the cart).
    - If `product.stock == 0`: The button is disabled and shows text "Out of Stock".
- **Cart Clearing Sync**:
  - The module listens to `cart:clear` event. On trigger, it resets the available stock display values to their initial values and enables all buttons (with "Add to Cart").

## HTML Structure

```html
<section class="productos-section" id="productos-root">
  <div class="productos-grid">
    
    <!-- Repeated Card structure for each product -->
    <article class="product-card" data-product-id="prod-1">
      <div class="product-card__img-container">
        <img class="product-card__image" src="https://images.unsplash.com/photo-1587829741301-dc798b83add3?w=500&auto=format&fit=crop" alt="Mechanical Keyboard" />
      </div>
      <div class="product-card__details">
        <h3 class="product-card__title">Mechanical Keyboard</h3>
        <p class="product-card__desc">Compact layout with tactile switches and customizable RGB lighting.</p>
        <div class="product-card__meta">
          <span class="product-card__price">$120.00</span>
          <span class="product-card__stock" id="product-stock-prod-1">5 available</span>
        </div>
        <button class="product-card__add-btn" id="add-btn-prod-1">Add to Cart</button>
      </div>
    </article>

  </div>
</section>
```

## Does NOT do

- **No Product Add/Edit Form**: Does not allow users or administrators to add, edit, or delete items from the catalog.
- **No Search or Filter Operations**: Does not support filtering by price range, search query matching, or category filtering.
- **No Product Detail Modal**: Clicking the card or image does not trigger a popup or page transition detailing product specs.
