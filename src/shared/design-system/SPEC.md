# SPEC — Design System

Module:       src/shared/design-system
Owner:        ui-designer
Dependencies: none
Dependents:   src/modules/productos, src/modules/carrito, src/modules/resumen
Version:      1.0

> RULE: Read this file before writing or modifying any code in this module.

---

## Responsibility

Define visual design tokens (colors, typography, spacing, shadows, borders, transitions) as CSS custom properties to ensure consistent, premium styling and dark-theme readiness across all modules.

## Dependencies

- None (base styling module).

## State

The design system is stateless but responds to the presence of a class name on the document node:
- `document.documentElement.className`: `"theme--light" | "theme--dark"` (determines which visual theme token set is applied to the viewport).

## Behavior

- **Theme Selection**:
  - By default, the system applies `--color-bg-base` using the light color palette values.
  - When the element `<html>` contains class `"theme--dark"`, all color tokens automatically switch to their dark mode equivalent values (e.g. background changes from slate-50 to slate-950, text changes from slate-900 to slate-50).
- **Interactive Transitions**:
  - Hover states: Interactive elements (`<button>`, `<a>`, `<input>`) must transition their background-color, border-color, and box-shadow over a duration of `0.2s` using a timing function of `cubic-bezier(0.4, 0, 0.2, 1)`.
  - Focus outlines: Elements focused via keyboard navigation must display a dual-ring focus outline using `--color-primary` with an offset of `2px`.
- **Scale Responsiveness**:
  - Text sizes scale down by a ratio of 0.85 on viewport widths less than `768px` (mobile layout) using CSS `clamp()` functions keyed to the root font-size.

## HTML Structure

The design system expects the root index file to reference these styling elements and fonts:

```html
<!DOCTYPE html>
<html lang="en" class="theme--light">
  <head>
    <!-- Google Fonts import for Outfit and Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500&family=Outfit:wght@600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="./src/shared/design-system/style.css">
  </head>
  <body>
    <!-- Layout Wrapper -->
    <div class="layout-grid">
      <!-- Embedded modules render here -->
    </div>
  </body>
</html>
```

The style stylesheet will define the following CSS custom properties inside the CSS `:root` selector:

- **Colors (Light Mode default)**:
  - `--color-primary`: Indigo Hue (`#6366f1`)
  - `--color-primary-hover`: Darker Indigo Hue (`#4f46e5`)
  - `--color-secondary`: Teal Hue (`#14b8a6`)
  - `--color-bg-base`: Very light grey-blue (`#f8fafc`)
  - `--color-bg-surface`: White (`#ffffff`)
  - `--color-text-primary`: Dark slate (`#0f172a`)
  - `--color-text-secondary`: Medium slate (`#475569`)
  - `--color-border`: Light slate grey (`#e2e8f0`)
  - `--color-danger`: Coral red (`#ef4444`)
  - `--color-success`: Emerald green (`#10b981`)
  - `--color-disabled`: Grey slate (`#cbd5e1`)
- **Spacing Scale**:
  - `--spacing-2xs`: `4px`
  - `--spacing-xs`: `8px`
  - `--spacing-sm`: `12px`
  - `--spacing-md`: `16px`
  - `--spacing-lg`: `24px`
  - `--spacing-xl`: `32px`
  - `--spacing-2xl`: `48px`
- **Typography**:
  - `--font-sans`: `'Inter', system-ui, sans-serif`
  - `--font-display`: `'Outfit', system-ui, sans-serif`
  - `--font-size-xs`: `0.75rem` (12px)
  - `--font-size-sm`: `0.875rem` (14px)
  - `--font-size-base`: `1rem` (16px)
  - `--font-size-md`: `1.25rem` (20px)
  - `--font-size-lg`: `1.5rem` (24px)
  - `--font-size-xl`: `2rem` (32px)
- **Shadows**:
  - `--shadow-sm`: `0 1px 2px 0 rgba(0, 0, 0, 0.05)`
  - `--shadow-md`: `0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -2px rgba(0, 0, 0, 0.1)`
  - `--shadow-lg`: `0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -4px rgba(0, 0, 0, 0.1)`
- **Border Radius**:
  - `--radius-sm`: `4px`
  - `--radius-md`: `8px`
  - `--radius-lg`: `12px`

## Does NOT do

- **No Component-Specific Class Styling**: Does not define style rules for layout blocks or individual module layouts (e.g. no `.cart-item` or `.catalog-grid` classes are defined here).
- **No Tailwind CSS**: Styling is handled purely by vanilla CSS using custom variables and local classes; Tailwind utility strings must not be compiled or used.
- **No Custom Icon Font Packs**: Does not link to external icon library stylesheets (like FontAwesome or Bootstrap Icons); all icon needs are addressed via inline vector SVGs.
