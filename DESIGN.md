# Design System Strategy: The Artisanal Editorial

## 1. Overview & Creative North Star
This design system is built upon the Creative North Star of **"The Digital Atelier."** 

We are moving away from the rigid, modular feel of traditional e-commerce. Instead, we treat the screen as a curated gallery space. The goal is to evoke the tactile sensation of unboxing a personalized heirloom. We achieve this through "Intentional Asymmetry"—placing high-quality imagery off-center to create a sense of movement—and "Tonal Depth," where the interface feels like layers of fine vellum and linen rather than pixels on a screen. 

The design rejects the "bootstrap" look by prioritizing negative space as a functional element, allowing the craftsmanship of the jewelry to breathe.

## 2. Color Palette & Surface Philosophy
The palette is rooted in warmth and sentiment. It utilizes a sophisticated range of neutrals and earthy terracotta tones to guide the eye without the harshness of high-contrast UI.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning or containment. Boundaries must be defined solely through background color shifts. 
- To separate a hero section from a product story, transition from `surface` (#fcf9f4) to `surface-container-low` (#f6f3ee).
- Visual interest is generated through these subtle tonal "steps" rather than structural lines.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of premium materials.
- **Base Layer:** `surface` (#fcf9f4) for global backgrounds.
- **Intermediate Layer:** `surface-container` (#f0ede8) for content sections.
- **Top Layer:** `surface-container-lowest` (#ffffff) for high-priority cards or "popping" interactive elements.

### The "Glass & Gradient" Rule
To avoid a flat, "out-of-the-box" appearance:
- **Floating Elements:** Use Glassmorphism. Apply `surface` at 70% opacity with a `24px` backdrop blur for navigation bars or floating action menus.
- **Warmth Gradients:** For primary CTAs and hero backgrounds, use a subtle linear gradient from `primary` (#7f4f47) to `primary_container` (#9b675e) at a 135-degree angle. This mimics the way light hits polished metal or clay.

## 3. Typography: The Editorial Voice
The type system relies on the interplay between the artisanal `Noto Serif` and the functional `Manrope`.

- **Display & Headlines (Noto Serif):** Used for storytelling and brand-led moments. The serif's bracketed serifs convey the human hand and the tools of the craft.
- **Body & Labels (Manrope):** A clean sans-serif that provides a modern, legible counterpoint. It keeps the "sentimental" brand from feeling "antique."

**Hierarchy Note:** 
- Use `display-lg` (3.5rem) with wide letter-spacing (-0.02em) for hero statements.
- Use `label-md` (0.75rem) in all-caps with +0.05em tracking for secondary metadata (e.g., "HANDMADE IN LONDON") to add a premium, boutique detail.

## 4. Elevation & Depth
We define hierarchy through **Tonal Layering** rather than traditional structural lines.

### The Layering Principle
Depth is achieved by "stacking" the surface tiers. Place a `surface-container-lowest` card on a `surface-container-low` section. This creates a soft, natural lift that mimics paper sitting on a desk.

### Ambient Shadows
Shadows must be "felt, not seen."
- **Standard Shadow:** `0px 12px 32px rgba(28, 28, 25, 0.05)`.
- The shadow color must always be a tinted version of `on-surface` (#1c1c19) at very low opacity to mimic natural, ambient light.
- Avoid pure black (#000000) shadows at all costs.

### The "Ghost Border" Fallback
If a border is absolutely necessary for accessibility (e.g., in a high-density form):
- Use `outline-variant` (#d6c2bf) at **15% opacity**.
- **Forbid:** 100% opaque, high-contrast borders. They break the soft, artisanal atmosphere.

## 5. Component Guidelines

### Buttons
- **Primary:** Gradient-filled (`primary` to `primary_container`), `roundness-full`, with `body-md` bold text.
- **Secondary:** Transparent background with a "Ghost Border" (15% opacity `outline-variant`).
- **Tertiary/Text:** `label-md` in `primary` color with a 1px underline that only appears on hover.

### Cards & Product Grids
- **Construction:** Use `surface-container-lowest` with `roundness-lg` (1rem). 
- **Separation:** **Forbid dividers.** Separate card content using `spacing-md` or subtle background shifts between the image area and the text area.
- **Image Treatment:** Use a slight `surface-variant` tint for image placeholders to maintain the warm aesthetic.

### Input Fields
- **Style:** Underline-only or softly filled (`surface-container-high`).
- **Roundedness:** `roundness-md` (0.75rem) on the top corners to maintain the "soft" theme.
- **States:** On focus, transition the background to `surface-container-lowest` and increase the ambient shadow—do not just change the border color.

### Signature Components
- **The "Story" Chip:** A selection chip using `secondary_container` (#f4dfcb) with a soft serif label, used for filtering by "Occasion" (e.g., *Anniversary*, *Birthdays*).
- **The Floating Atelier Bar:** A glassmorphic navigation element that sits at the bottom of the screen, allowing the jewelry photography to take up the full viewport height.

## 6. Do's and Don'ts

### Do:
- **Do** use intentional asymmetry. Place a product image at 60% width and let the typography bleed into the white space.
- **Do** use large amounts of `surface` background to create a feeling of luxury and "unhurried" browsing.
- **Do** ensure all jewelry photography has a consistent warm white balance to match the `background` token (#fcf9f4).

### Don't:
- **Don't** use 100% black typography. Always use `on-surface` (#1c1c19) for a softer, dark slate finish.
- **Don't** use sharp 90-degree corners. Even for "square" elements, the minimum radius is `roundness-sm` (0.25rem).
- **Don't** use standard dividers or horizontal rules. If you feel the need for a line, increase the vertical whitespace by 2x instead.