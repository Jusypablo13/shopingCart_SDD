# Spec-Driven Development (SDD) — Shopping Cart Specification Template

Welcome to the Spec-Driven Development (SDD) repository for the Shopping Cart application. This repository contains zero implementation code (no HTML, CSS, or JavaScript); instead, it contains **100% precise, co-located specifications** (`SPEC.md` files). 

In SDD, **the specification is the product, and code is merely the compiler-produced artifact**. By designing a system with full precision before writing code, we remove ambiguity, eliminate scope creep, and enable developers or AI agents to construct the system correctly on the first attempt without asking questions.

---

## 📁 Repository Structure

This repository follows the co-location principle of SDD, where each specification file lives next to where its corresponding source implementation files would go.

```text
shopingCart_SDD/
├── docs/
│   ├── vision.SPEC.md           #1 Global vision: What and for whom
│   ├── architecture.SPEC.md     #2 Global architecture & strict technical constraints
│   └── acceptance.SPEC.md       #3 Acceptance criteria & QA manual test suites (Definition of Done)
└── src/
    ├── shared/
    │   └── design-system/
    │       └── SPEC.md          #4 Colors, typography, spacing, shadows, and animations
    └── modules/
        ├── productos/
        │   └── SPEC.md          #5 Product catalog schema, state, and stock behaviors
        ├── carrito/
        │   └── SPEC.md          #6 Cart management state, operations, and localStorage sync
        └── resumen/
            └── SPEC.md          #7 Totals calculation arithmetic, promo codes, and confirmation
```

---

## 🧠 What is Spec-Driven Development (SDD)?

Spec-Driven Development is a software design methodology optimized for human-AI pair programming and high-reliability systems. It operates under a few core principles:

1. **The Single Source of Truth**: The `SPEC.md` files represent the absolute source of truth. If a feature or constraint is not explicitly declared in the spec, it does not exist.
2. **Co-location Principle**: Specifications live alongside the code they describe. For example, the spec for the cart module (`src/modules/carrito/SPEC.md`) lives in the same folder where `index.js` and `style.css` will be written.
3. **Behavior Over Syntax**: Specifications describe data types, state changes, user interactions, and validation boundaries. They do not dictate implementation code (no Javascript, framework syntax, or direct styles).
4. **No Ambiguity**: Phrases like "maybe", "probably", "probably handles", or "TBD" are forbidden. Edge cases must be resolved at the specification stage.

---

## 📝 Anatomy of an SDD Spec File

Every module specification must include the following **6 mandatory sections** in this exact order:

| Section | Description |
| :--- | :--- |
| 📌 **Responsibility** | A single sentence outlining the module's scope and boundary. |
| 🔗 **Dependencies** | A declaration of other modules that must exist before this one can be built. |
| 💾 **State** | The exact, typed data structures managed by the module (field names, types). |
| ⚙️ **Behavior** | Step-by-step description of user actions and the system's exact response (test cases). |
| 🖼️ **HTML Structure** | Crucial DOM elements with their exact `class` and `id` tags to prevent integration issues. |
| 🚫 **Does NOT do** | A list of at least 3 explicit limits to protect against scope creep. |

> **Note on Docs**: High-level files (such as `vision.SPEC.md` and `architecture.SPEC.md`) do not have an HTML Structure section. They replace it with **User Experience Rules** and **Technical Stack Rules** respectively.

---

## 🚀 How to Replicate SDD in Future Projects

### Scenario A: Starting a New Project from Scratch
1. **Define the Foundation (`docs/`)**:
   - Create `docs/vision.SPEC.md` to establish the "what" and "for whom".
   - Create `docs/architecture.SPEC.md` to nail down global tech rules (frameworks, storage, libraries) and module coordination patterns.
   - Create `docs/acceptance.SPEC.md` to define the "Definition of Done" and step-by-step manual test cases.
2. **Setup the Base Design System (`src/shared/design-system/`)**:
   - Create `src/shared/design-system/SPEC.md` containing typography, color codes, spacing scales, and global responsive layouts.
3. **Module Partitioning (`src/modules/`)**:
   - Partition your application into independent, decoupled modules.
   - Create a folder for each module (e.g. `src/modules/billing/`, `src/modules/auth/`).
   - Create a `SPEC.md` inside each folder *before* writing any code.
4. **Review Constraints**:
   - Ensure every `SPEC.md` answers all edge cases (e.g. what happens when values are negative? what happens on page reload?).
   - Ensure each module lists at least 3 items under "Does NOT do".

### Scenario B: Retrofitting SDD into an Existing Codebase
1. **Document Global Architecture First**:
   - Analyze your current tech stack and write `docs/architecture.SPEC.md`. This locks down what libraries are allowed and how existing state is managed.
2. **Isolate Legacy Modules**:
   - Choose one module/widget at a time (e.g., the checkout page or navigation bar).
   - Create a `SPEC.md` inside that module's folder. Document its existing state and behaviors exactly as they are.
3. **Align code with HTML Specs**:
   - Ensure the `class` and `id` structures documented in the new `SPEC.md` match what is currently rendered in your legacy templates.
4. **Specify New Features First**:
   - When adding a new feature, require that the `SPEC.md` is updated and approved *before* any pull request containing code changes is opened.

---

## 🤖 Leveraging AI with SDD

SDD is a superpower when working with LLMs or autonomous coding agents (like Gemini, Claude, or Copilot):
* **Context Anchoring**: Feed the LLM your `docs/architecture.SPEC.md` and `src/modules/<name>/SPEC.md` as context before asking it to write a feature. This guarantees the AI respects your code organization, class names, state names, and stack constraints.
* **Prompt-to-Spec Pipeline**: Instead of asking the AI to "write a checkout widget," ask it to "write an SDD SPEC.md for a checkout widget." Review the spec first, edit it for design choices, and then ask the AI: "Now implement the code that satisfies this spec."
* **Deterministic Code Generation**: An AI writing code against a mature SDD spec will generate near-bug-free code matching your system architecture on the first try.
