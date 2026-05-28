---
name: Institutional Heritage
colors:
  surface: '#fcf8f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0edec'
  surface-container-high: '#ebe7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#43474e'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#74777f'
  outline-variant: '#c4c6cf'
  surface-tint: '#476083'
  primary: '#000613'
  on-primary: '#ffffff'
  primary-container: '#001f3f'
  on-primary-container: '#6f88ad'
  inverse-primary: '#afc8f0'
  secondary: '#775a19'
  on-secondary: '#ffffff'
  secondary-container: '#fed488'
  on-secondary-container: '#785a1a'
  tertiary: '#040604'
  on-tertiary: '#ffffff'
  tertiary-container: '#1d1f1c'
  on-tertiary-container: '#858783'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d4e3ff'
  primary-fixed-dim: '#afc8f0'
  on-primary-fixed: '#001c3a'
  on-primary-fixed-variant: '#2f486a'
  secondary-fixed: '#ffdea5'
  secondary-fixed-dim: '#e9c176'
  on-secondary-fixed: '#261900'
  on-secondary-fixed-variant: '#5d4201'
  tertiary-fixed: '#e3e3de'
  tertiary-fixed-dim: '#c6c7c2'
  on-tertiary-fixed: '#1a1c19'
  on-tertiary-fixed-variant: '#454744'
  background: '#fcf8f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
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
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
  quote:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '400'
    lineHeight: '1.5'
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 32px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style
The design system for ACEBRA Paraná is anchored in the concept of "The Living Archive." It projects authority, intellectual rigor, and cultural heritage through an editorial-inspired aesthetic that blends the gravitas of a prestigious academy with the visual clarity of a modern museum.

The style is **Minimalist-Luxury**. It prioritizes generous whitespace, cinematic imagery, and high-contrast typography to create an atmosphere of quiet confidence. Every element is designed to evoke an emotional response of respect and inspiration, positioning the institution as a custodian of education and culture in Brazil.

## Colors
The palette is rooted in tradition but executed with modern precision. 

- **Deep Navy Blue (#001F3F):** Represents the core authority and institutional stability. Used for primary branding, deep-toned backgrounds, and primary text.
- **Gold (#C5A059):** Applied sparingly as a mark of excellence. Reserved for accents, key calls to action, and subtle decorative elements like borders or icons.
- **Museum Beige (#F5F5F0):** Provides a sophisticated alternative to pure white, softening the UI and providing a canvas that feels like premium paper or stone gallery walls.
- **Dark Neutral (#0A0A0A):** Used for deep-mode sections or high-contrast footers to ground the visual experience.

## Typography
The typographic hierarchy relies on the tension between the classicism of **Playfair Display** and the functional clarity of **Inter**.

Headlines should be set with tight letter-spacing to enhance their "cinematic" feel. Use the `label-caps` style for section headers and breadcrumbs to maintain a professional, organized structure. Large body text (`body-lg`) is encouraged for introductory paragraphs to maintain the editorial rhythm. Ensure all serif headlines maintain high contrast against backgrounds to preserve their elegant silhouettes.

## Layout & Spacing
This design system employs a **Fixed Grid** philosophy for desktop to maintain a controlled, gallery-like composition. 

- **Desktop:** A 12-column grid with 64px margins and 32px gutters. Content is often offset to create asymmetrical, editorial layouts that allow photography to breathe.
- **Tablet:** 8-column grid with 32px margins.
- **Mobile:** 4-column grid with 20px margins.

Spacing follows an 8px base unit. Use generous vertical rhythm (`128px` or `160px` between major sections) to denote shifts in content and provide a sense of luxury and importance.

## Elevation & Depth
Depth is conveyed through **Tonal Layers** and **Low-Contrast Outlines** rather than aggressive shadows. 

- **Surfaces:** Use the secondary background color (Museum Beige) to create subtle separation between content blocks.
- **Outlines:** Use 1px solid borders in a slightly darker shade of the background color or a faint Gold (#C5A059) for high-importance elements.
- **Shadows:** When necessary, use "Ambient Shadows"—extremely diffused (20-40px blur), low-opacity (5%) shadows tinted with Navy to lift cards off the background without breaking the minimalist aesthetic.

## Shapes
The shape language is **Sharp (0)**. 

To reinforce the institutional and architectural nature of the brand, elements use 0px border radii. This produces crisp, clean lines that evoke the feeling of framed portraits, marble plinths, and traditional printing. Only circular elements (like avatars or specific icon containers) deviate from this rule.

## Components

- **Buttons:** Primary buttons are solid Navy with Gold text or vice versa. Ghost buttons use a 1px Navy or Gold border with uppercase label-caps. Hover states should involve a subtle background color shift or the appearance of a thin Gold underline.
- **Cards:** Defined by sharp edges and generous internal padding (min 32px). Use thin 1px Gold top-borders to signify "Premium" content categories.
- **Input Fields:** Minimalist design with only a bottom border (1px Navy). Labels sit above in `label-caps` style. Focus state changes the bottom border to Gold.
- **Lists:** Institutional lists (like member directories) use wide horizontal rows separated by 1px light beige dividers, emphasizing a clean, chronological or alphabetical flow.
- **Imagery:** All photography must use a consistent color grade—slightly desaturated with deep blacks. Use subtle Navy-to-transparent gradients over images to ensure text legibly overlays "cinematic" hero sections.
- **Navigation:** A sophisticated, high-clearance header. Links use `label-caps`. The active state is indicated by a 2px Gold underline or a change in weight.