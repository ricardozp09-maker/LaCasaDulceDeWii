---
name: Dulce Encanto
colors:
  surface: '#fdf9f0'
  surface-dim: '#dddad1'
  surface-bright: '#fdf9f0'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ea'
  surface-container: '#f1eee5'
  surface-container-high: '#ece8df'
  surface-container-highest: '#e6e2d9'
  on-surface: '#1c1c17'
  on-surface-variant: '#534346'
  inverse-surface: '#31312b'
  inverse-on-surface: '#f4f0e8'
  outline: '#857275'
  outline-variant: '#d8c1c4'
  surface-tint: '#92465a'
  primary: '#92465a'
  on-primary: '#ffffff'
  primary-container: '#f497ad'
  on-primary-container: '#722d41'
  inverse-primary: '#ffb1c2'
  secondary: '#3e6659'
  on-secondary: '#ffffff'
  secondary-container: '#bde9d8'
  on-secondary-container: '#426a5d'
  tertiary: '#775a12'
  on-tertiary: '#ffffff'
  tertiary-container: '#d2ad5e'
  on-tertiary-container: '#594000'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9e0'
  primary-fixed-dim: '#ffb1c2'
  on-primary-fixed: '#3d0319'
  on-primary-fixed-variant: '#752f43'
  secondary-fixed: '#c0ecdb'
  secondary-fixed-dim: '#a4d0bf'
  on-secondary-fixed: '#002018'
  on-secondary-fixed-variant: '#254e42'
  tertiary-fixed: '#ffdfa0'
  tertiary-fixed-dim: '#e8c170'
  on-tertiary-fixed: '#261a00'
  on-tertiary-fixed-variant: '#5c4300'
  background: '#fdf9f0'
  on-background: '#1c1c17'
  surface-variant: '#e6e2d9'
typography:
  display-lg:
    fontFamily: Bricolage Grotesque
    fontSize: 56px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Bricolage Grotesque
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Bricolage Grotesque
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Bricolage Grotesque
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  section-padding: 80px
---

## Brand & Style
The design system is built to evoke the warmth of a high-end artisanal bakery. It balances the precision of professional pastry-making with the whimsical, "home-made" charm of an boutique shop. The brand personality is welcoming, indulgent, and trustworthy.

The visual style is a fusion of **Minimalism** and **Tactile Softness**. We utilize a light-drenched "Cream" canvas to allow the pastel colors to pop without feeling overwhelming. The interface should feel edible—soft textures, gentle transitions, and a focus on high-quality food photography. The goal is to create an emotional response of delight and comfort, mirroring the experience of tasting a fresh pastry.

## Colors
The palette is inspired by confectionery ingredients:
- **Primary (Rose Pink):** Used for primary actions, branding, and highlighting "sweet" moments.
- **Secondary (Mint Green):** Used for freshness, organic associations, and success states.
- **Tertiary (Soft Gold):** Reserved for premium offerings, loyalty rewards, and "Artisanal" badges.
- **Neutral (Cream):** The primary background color to avoid the harshness of pure white.
- **Warm Accent (Terracotta/Warm Brown):** Used for text and delicate borders to maintain a softer contrast than pure black.

Avoid using pure black (#000000) anywhere in the design system; use the warm accent or a deep chocolate brown for high-contrast text.

## Typography
We use **Bricolage Grotesque** for headlines to provide a "hand-crafted" yet modern feel. Its quirky terminals and variable-width characteristics mimic the unique nature of artisanal goods. 

For body text, **Plus Jakarta Sans** provides a soft, geometric clarity that ensures legibility while maintaining a friendly, rounded aesthetic. 

**Usage Notes:**
- Keep line lengths for body text between 45-75 characters for maximum comfort.
- Use the Soft Gold color for specific script-like decorative accents or sub-headlines.
- High-level displays (Display-LG) should use tighter letter spacing to emphasize the "baked together" feel.

## Layout & Spacing
The layout follows a **Fluid Grid** model with generous white space to evoke a premium, unhurried atmosphere. 

- **Desktop:** 12-column grid with 24px gutters. Content is centered with a max-width of 1280px.
- **Mobile:** Single column with 20px side margins.
- **Rhythm:** We use an 8px base unit. Component internal padding should favor larger horizontal values (e.g., 16px top/bottom, 24px left/right) to create "airy" buttons and cards.
- **Negative Space:** Use 80px to 120px of vertical space between major landing page sections to maintain the "Minimalist" brand pillar.

## Elevation & Depth
The design system uses **Ambient Shadows** and **Tonal Layers** rather than heavy physical metaphors. 

- **Level 1 (Cards/Inputs):** A very soft, diffused shadow using the primary rose pink or warm accent color at 5-10% opacity. This creates a "glow" rather than a drop-shadow.
- **Level 2 (Modals/Active States):** Increased blur (24px+) with a slightly higher opacity to suggest the element is floating.
- **Glassmorphism:** Use subtle backdrop blurs (8px to 12px) for navigation bars and overlays to maintain a sense of lightness and depth, allowing the cream background to peek through.
- **Borders:** Use thin, 1px borders in a slightly darker shade of the background (e.g., #F0E6D2) to define areas without adding visual weight.

## Shapes
The shape language is dominated by **Rounded** forms (8px to 24px radius). There are no sharp corners in this design system, as sharp angles conflict with the "sweet and soft" brand personality.

- **Standard Elements (Buttons/Inputs):** 0.5rem (8px).
- **Cards & Containers:** 1rem (16px).
- **Promotional Banners:** 1.5rem (24px) to create a distinctive, friendly frame for photography.
- **Pill Shapes:** Used exclusively for tags, chips, and the "Referral Program" badges to signify they are interactive and playful.

## Components
- **Buttons:** Large, rounded-md with a slight 2px vertical offset on hover to simulate a "squishy" press. Primary buttons use Rose Pink with white text; secondary buttons use Mint Green.
- **Product Cards:** Soft-edged containers with a 1px delicate border. The product image should have a subtle zoom-in transition on hover. Text is centered below the image using the Warm Accent color.
- **Inputs:** Cream-filled backgrounds with Soft Gold focus borders. Labels are placed above the field in Label-MD style.
- **Referral Section:** This component breaks the standard grid. Use a Mint Green background with "floating" illustrative icons (cupcakes/hearts). Use a playful, larger headline font.
- **Chips/Tags:** Used for dietary labels (e.g., "Gluten-Free", "Vegan"). Use secondary colors at 20% opacity with saturated text for high legibility and a "candy wrapper" aesthetic.
- **Illustrative Icons:** Custom-drawn, thin-line icons with rounded ends. Icons should occasionally "break the container" (bleed over edges) to emphasize creativity.