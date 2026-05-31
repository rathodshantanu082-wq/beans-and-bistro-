---
name: Obsidian & Gold
colors:
  surface: '#1d100c'
  surface-dim: '#1d100c'
  surface-bright: '#463530'
  surface-container-lowest: '#170b07'
  surface-container-low: '#261814'
  surface-container: '#2a1c18'
  surface-container-high: '#362622'
  surface-container-highest: '#41312c'
  on-surface: '#f7ddd5'
  on-surface-variant: '#d3c3c0'
  inverse-surface: '#f7ddd5'
  inverse-on-surface: '#3d2d28'
  outline: '#9b8e8b'
  outline-variant: '#4f4442'
  surface-tint: '#ddc0ba'
  primary: '#ddc0ba'
  on-primary: '#3e2c28'
  primary-container: '#2b1b17'
  on-primary-container: '#9a817b'
  inverse-primary: '#6f5954'
  secondary: '#c8c6c3'
  on-secondary: '#30312e'
  secondary-container: '#474744'
  on-secondary-container: '#b6b5b1'
  tertiary: '#e9c349'
  on-tertiary: '#3c2f00'
  tertiary-container: '#cca830'
  on-tertiary-container: '#4f3e00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#fadcd5'
  primary-fixed-dim: '#ddc0ba'
  on-primary-fixed: '#271814'
  on-primary-fixed-variant: '#56423d'
  secondary-fixed: '#e4e2de'
  secondary-fixed-dim: '#c8c6c3'
  on-secondary-fixed: '#1b1c1a'
  on-secondary-fixed-variant: '#474744'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#1d100c'
  on-background: '#f7ddd5'
  surface-variant: '#41312c'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style
The design system for this high-end café centers on a "Modern Heritage" aesthetic. It balances the warmth of a traditional bistro with the sharp, high-contrast precision of a contemporary tech-enabled space. The brand personality is sophisticated yet welcoming, targeting a diverse demographic ranging from focused remote workers to social families.

The visual style is a fusion of **Minimalism** and **Glassmorphism**. It utilizes heavy whitespace (or "dark-space" in this context) to allow high-end cinematic imagery of artisanal coffee and pastries to serve as the primary visual driver. The interface should feel expensive, curated, and tranquil.

## Colors
This design system operates primarily in a dark-mode environment to evoke the intimate atmosphere of a premium evening bistro.

- **Primary (Espresso):** The foundation of the UI. Used for all main backgrounds to create a deep, immersive experience.
- **Secondary (Cream):** Used primarily for body text and high-contrast surfaces to ensure legibility and a sense of cleanliness.
- **Accent (Muted Gold):** Reserved for moments of conversion, luxury branding, and critical highlights. It should be used sparingly to maintain its impact.
- **Neutral (Roasted Bean):** A lighter brown shade used for borders, inactive states, and secondary surface layers to provide depth without breaking the dark aesthetic.

## Typography
The typography strategy creates a high-contrast dialogue between the editorial elegance of **Playfair Display** and the functional clarity of **Inter**.

- **Display & Headlines:** Always set in Playfair Display. For a premium feel, use tighter letter-spacing on larger sizes.
- **Body Text:** Inter is used for all long-form content and UI labels to ensure maximum readability for remote workers and students browsing menus.
- **Captions & Labels:** Small labels should use Inter with increased letter-spacing and uppercase styling to denote a "designer" touch on menu categories and pricing.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy for desktop to maintain a curated, boutique look, while transitioning to a fluid model for mobile. 

- **Desktop:** 12-column grid with generous 64px outer margins. This creates the "expensive" sense of space common in luxury fashion and dining sites.
- **Rhythm:** An 8px linear scale is used for all internal component spacing (padding, gaps).
- **Negative Space:** Use intentionally large vertical gaps (80px - 120px) between sections to allow the high-end imagery to breathe.

## Elevation & Depth
Depth is achieved through **Glassmorphism** and **Tonal Layering** rather than traditional drop shadows.

1.  **Base Layer:** Solid Espresso (#2B1B17).
2.  **Surface Layer (Cards):** A slightly lighter tint of the base color with a very subtle 1px border (#40302B) to define edges.
3.  **Glass Layer (Navigation/Overlays):** A semi-transparent blur (20px) using the Primary color at 70% opacity. This allows background imagery to peek through, creating a cinematic, layered feel.
4.  **Shadows:** When used, shadows should be "Ambient"—extremely soft, elongated, and tinted with the primary espresso hue rather than pure black.

## Shapes
The shape language is organic and approachable. By utilizing **Pill-shaped** containers for interactive elements, the design system counters the "coldness" of the dark-mode palette.

- **Primary Buttons:** Full pill shape.
- **Cards:** Large radius (rounded-xl) to feel soft and welcoming.
- **Selection Controls:** Use perfect circles for radio buttons and highly rounded squares for checkboxes.

## Components
- **Buttons:** Primary buttons use the Muted Gold accent with Primary (Espresso) text. High-radius (pill) corners are mandatory.
- **Input Fields:** Use a "minimalist" style—bottom-border only or very subtle filled backgrounds with 0% initial border opacity, becoming visible on focus.
- **Cards:** Utilize the "Surface Layer" logic. Menu items are displayed in cards with a subtle 1px border. On hover, the border transitions to Muted Gold.
- **Chips/Badges:** Used for dietary labels (e.g., "Vegan," "Gluten-Free"). These should be outlined with thin strokes and uppercase Inter labels.
- **Glass Navigation:** The top navigation bar should be a floating glassmorphic element that blurs the content behind it as the user scrolls.
- **Imagery:** All photos should have a consistent "cinematic" grade—warm highlights, deep shadows, and shallow depth of field.