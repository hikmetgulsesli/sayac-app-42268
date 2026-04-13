# Design System Specification: Editorial Precision

This document outlines the visual and structural language for a high-end, minimalist counter experience. We are moving away from the "utility app" aesthetic toward a "Digital Chronograph" feel—focusing on tactile depth, typographic authority, and an uncompromising rejection of cluttered interface conventions.

---

### 1. Creative North Star: The Digital Chronograph
The goal of this design system is to treat time and count as precious data. We avoid the "generic SaaS" look by utilizing **Tonal Layering** instead of lines and **Intentional Asymmetry** to guide the eye. The experience should feel like a premium physical device—cool to the touch, silent, and perfectly calibrated. We prioritize breathing room (negative space) to ensure the counter digits remain the undisputed protagonist of the layout.

---

### 2. Color & Surface Architecture
We define space through light and shadow, not through strokes. 

#### The "No-Line" Rule
**Standard 1px borders are strictly prohibited.** To section content, designers must use background shifts. For example, a `surface-container-high` card should sit atop a `surface` background. If the transition feels too soft, increase the padding rather than adding a line.

#### Surface Hierarchy & Nesting
Depth is achieved through the physical "stacking" of layers. 
- **Base Level:** `surface` (#0e0e0e) – The infinite void.
- **Sectioning:** `surface-container-low` (#131313) – For subtle grouping.
- **Interactive Elements:** `surface-container-high` (#1f2020) – For primary interaction zones.
- **Floating/Active:** `surface-bright` (#2b2c2c) – For elements requiring immediate focus.

#### The Glass & Gradient Rule
To add "soul" to the minimalist charcoal palette:
- **Primary Action (Plus):** Use a subtle linear gradient from `primary` (#66dd8b) to `primary-container` (#005227) at a 135-degree angle.
- **Glassmorphism:** Overlays (like reset confirmations) must use `surface-container-highest` at 70% opacity with a `20px` backdrop-blur to allow the counter digits to ghost through the background.

---

### 3. Typography: Editorial Authority
We pair the utilitarian precision of **Inter** with the architectural character of **Space Grotesk**.

*   **Display & Headlines (Space Grotesk):** Used for the counter digits and primary headers. This typeface brings a technical, bespoke feel that distinguishes the app from a system-default utility.
*   **Body & Labels (Inter):** Used for metadata, instructions, and button labels. Inter’s high x-height ensures readability against the deep charcoal background.
*   **The Monospace Requirement:** All numerical increments must utilize a tabular-spaced variant or a dedicated mono-font within the Space Grotesk family to ensure that as the count grows (e.g., from 9 to 10), the layout remains perfectly static.

---

### 4. Elevation & Depth
We eschew traditional drop shadows in favor of **Ambient Glows**.

- **The Layering Principle:** Always move from Dark (bottom) to Light (top). A `surface-container-lowest` card should never sit on a `surface-bright` background; it breaks the physical logic of the system.
- **Ambient Shadows:** For floating elements, use a shadow color tinted with `surface-tint` (#66dd8b) at 5% opacity. Blur should be high (30px+) with 0 offset to create a "natural lift."
- **The Ghost Border:** If a boundary is required for accessibility, use `outline-variant` (#484848) at **15% opacity**. It should be felt, not seen.

---

### 5. Component Logic

#### The Counter Display (Primary Component)
- **Style:** `display-lg` typography. 
- **Layout:** Positioned with intentional asymmetry—slightly off-center or top-aligned—to break the "template" feel.
- **Background:** Set against `surface-container-lowest` to create a "well" effect, making the digits feel recessed into the interface.

#### Buttons (Tactile Triggers)
- **Primary (Plus):** Uses the Emerald gradient (`primary` to `primary-dim`). Shape: `lg` roundedness (1rem). 
- **Secondary (Minus):** Uses `secondary-container` (#2d3d4b) with `on-secondary-container` (#b1c1d3) text. No gradient.
- **Tertiary (Reset):** `surface` background with `tertiary` (#ff9b91) text. On hover, transition to a subtle `error-container` (#7f2927) glow.

#### Cards & Lists
- **Rule:** No dividers. Use `8px` of vertical space between list items. 
- **Active State:** Instead of a border, an active list item should shift from `surface` to `surface-container-high`.

#### Additional Contextual Components
- **The "Haptic" Progress Bar:** A thin (2px) track using `outline-variant` with a `primary` fill to show progress toward a set goal.
- **Quick-Action Chips:** `sm` roundedness, using `surface-variant` for the container. These should "float" near the counter for rapid setting adjustments.

---

### 6. Do’s and Don’ts

#### Do
*   **DO** use whitespace as a structural element. If an element feels cramped, double the padding.
*   **DO** use "Space Grotesk" for all large numeric data to maintain the brand’s technical edge.
*   **DO** utilize the `surface-bright` token for hover states to create a "lighting up" effect.

#### Don’t
*   **DON’T** use pure white (#FFFFFF) for text. Use `on-surface` (#e7e5e5) to reduce eye strain in dark mode.
*   **DON’T** use 1px solid dividers. If you need to separate content, use a 12px gap or a tonal shift.
*   **DON’T** use standard "Material" shadows. If an object doesn't feel like it’s lifting off the screen naturally, adjust the tonal layering instead of adding a shadow.