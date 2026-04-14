# Design System Specification: The Living Laboratory

## 1. Overview & Creative North Star
**Creative North Star: "The Digital Curator"**
This design system moves away from the sterile, rigid grids of traditional medical apps and the chaotic vibrance of fitness trackers. Instead, it adopts the persona of a high-end digital curator. The experience should feel like an editorial wellness magazine—sophisticated, breathable, and authoritative—powered by silent, invisible intelligence. 

We break the "app template" look through **intentional asymmetry** and **tonal depth**. Instead of centering everything, we use offset headlines and varied card widths to create a rhythmic, human flow. The goal is to balance scientific precision (data) with lifestyle warmth (optimism).

---

## 2. Colors: Vitality through Tonal Sophistication
Our palette uses Material Design 3 logic but applies it with an editorial eye.

### The "No-Line" Rule
**Borders are prohibited for sectioning.** To define boundaries, you must use background color shifts. A `surface-container-low` section sitting on a `surface` background provides all the definition a user needs. This keeps the UI feeling expansive and "unboxed."

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like stacked sheets of fine vellum paper.
*   **Base:** `surface` (#f6faf7)
*   **Secondary Content:** `surface-container-low` (#f1f5f2)
*   **Interactive Cards:** `surface-container-lowest` (#ffffff) for a "pop" effect.
*   **Deep Content:** `surface-container-high` (#e5e9e6) for utility bars or footer areas.

### The "Glass & Gradient" Rule
To elevate the "Intelligence" aspect of the app:
*   **Glassmorphism:** Use semi-transparent versions of `surface_bright` with a 20px-30px backdrop-blur for floating navigation or overlay headers.
*   **Signature Gradients:** For primary CTAs and Hero sections, use a subtle linear gradient from `primary` (#0d631b) to `primary_container` (#2e7d32) at a 135-degree angle. This adds "soul" and dimension that flat color cannot replicate.

---

## 3. Typography: The Editorial Voice
We use a dual-font system to balance clinical accuracy with lifestyle approachability.

*   **Display & Headlines (Manrope):** A geometric sans-serif that feels modern and optimistic. Use `display-lg` (3.5rem) with tight letter-spacing for high-impact wellness quotes or daily summaries.
*   **Titles & Body (Inter):** Chosen for its exceptional legibility at small sizes. This is our "Scientific" voice.
*   **Hierarchy Tip:** Pair a `headline-sm` in Manrope with a `label-md` in Inter (all caps, tracked out +10%) to create a high-end, information-dense header that feels like a premium health report.

---

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are too "heavy" for a health app. We achieve depth through light.

*   **The Layering Principle:** Place a `surface-container-lowest` card on a `surface-container-low` background. The contrast is enough to create a "soft lift."
*   **Ambient Shadows:** Use only when a component must float (e.g., a FAB or Modal). 
    *   *Shadow:* `0px 12px 32px rgba(24, 29, 27, 0.06)` (A tinted shadow using `on_surface`).
*   **The "Ghost Border" Fallback:** If accessibility requires a stroke (e.g., in high-glare environments), use the `outline_variant` (#bfcaba) at **15% opacity**. Never use a 100% opaque border.

---

## 5. Components

### Buttons
*   **Primary:** Gradient fill (`primary` to `primary_container`), `xl` (1.5rem) rounded corners. White text (`on_primary`).
*   **Secondary:** `secondary_container` fill with `on_secondary_container` text. No border.
*   **Tertiary:** Ghost style. No background. Use `tertiary` (#884200) text for high-energy "Action" prompts.

### Cards & Lists
*   **The Divider Ban:** Strictly forbid 1px lines between list items. Use 16px of vertical whitespace or alternating `surface-container` shifts to separate data points.
*   **Nutrient Cards:** Use `xl` (1.5rem) corner radius. Use `secondary_fixed` (#cee5ff) backgrounds for data-heavy insights to signal "Trust/Data."

### Inputs & Fields
*   **Focus State:** Instead of a heavy border, a focused input should shift its background color from `surface-container-highest` to `surface-container-lowest` with a subtle `primary` glow.

### Data Visualizations
*   **The "Living" Graph:** Use soft, rounded line caps for charts. Areas under curves should use a gradient fade from `secondary` (#00639a) to transparent, suggesting fluidity rather than static data.

### Signature Component: The "Intelligence Sheet"
A bottom sheet utilizing **Glassmorphism**. A `surface_variant` with 70% opacity and a heavy blur. This is used for AI-driven food analysis, making the insights feel like they are floating over the user's real-world data.

---

## 6. Do's and Don'ts

### Do:
*   **Do** use asymmetrical layouts (e.g., a 2-column grid where the left column is 60% and the right is 40%).
*   **Do** use `tertiary` (Orange) sparingly—only for "Energy" or "Urgent" insights (e.g., a blood sugar spike).
*   **Do** embrace negative space. If a screen feels full, remove a container, don't shrink the text.

### Don't:
*   **Don't** use pure black (#000000) for text. Use `on_surface` (#181d1b) for a softer, more premium feel.
*   **Don't** use "Alert" Red for everything. Use `error` (#ba1a1a) only for medical criticalities; use `tertiary` for general warnings.
*   **Don't** use sharp 90-degree corners. Everything must have at least a `sm` (0.25rem) radius to maintain the "approachable" brand promise.