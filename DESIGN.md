---
name: Eco-Minimalist Narrative
colors:
  surface: '#fff8f3'
  surface-dim: '#e1d9cf'
  surface-bright: '#fff8f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf2e8'
  surface-container: '#f6ece3'
  surface-container-high: '#f0e7dd'
  surface-container-highest: '#eae1d7'
  on-surface: '#1f1b15'
  on-surface-variant: '#424843'
  inverse-surface: '#343029'
  inverse-on-surface: '#f8efe5'
  outline: '#727972'
  outline-variant: '#c2c8c0'
  surface-tint: '#466550'
  primary: '#163422'
  on-primary: '#ffffff'
  primary-container: '#2d4b37'
  on-primary-container: '#99baa1'
  inverse-primary: '#adcfb4'
  secondary: '#8c4e37'
  on-secondary: '#ffffff'
  secondary-container: '#feae91'
  on-secondary-container: '#793f29'
  tertiary: '#332e1d'
  on-tertiary: '#ffffff'
  tertiary-container: '#4a4432'
  on-tertiary-container: '#bab19a'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c8ebd0'
  primary-fixed-dim: '#adcfb4'
  on-primary-fixed: '#022110'
  on-primary-fixed-variant: '#2f4d39'
  secondary-fixed: '#ffdbcf'
  secondary-fixed-dim: '#ffb59b'
  on-secondary-fixed: '#380d00'
  on-secondary-fixed-variant: '#6f3722'
  tertiary-fixed: '#ece2c9'
  tertiary-fixed-dim: '#cfc6ae'
  on-tertiary-fixed: '#201b0c'
  on-tertiary-fixed-variant: '#4c4634'
  background: '#fff8f3'
  on-background: '#1f1b15'
  surface-variant: '#eae1d7'
typography:
  headline-xl:
    fontFamily: Source Serif 4
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: Source Serif 4
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Source Serif 4
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Source Serif 4
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style

The brand personality for the design system is rooted in "Modern Stewardship"—a blend of organic warmth and systematic efficiency. The target audience is the conscious consumer in Peru who values both environmental impact and high-quality design. The UI must evoke a sense of calm, reliability, and tactile quality, making the act of sustainable shopping feel like a premium, effortless ritual.

The design style is **Organic Minimalism**. It leverages heavy whitespace and a restricted, nature-inspired palette to let product photography (focused on sustainable textures) take center stage. While the layout is clean and professional, the subtle use of soft edges and warm background tones prevents the interface from feeling clinical, instead fostering a welcoming, community-oriented atmosphere.

## Colors

The color strategy is inspired by the diverse Peruvian landscape—from the Andean soil to the Amazonian canopy. 

- **Primary (Forest Green):** Used for primary actions, brand presence, and high-level navigation. It represents growth and environmental commitment.
- **Secondary (Warm Terracotta):** An accent color used sparingly for calls to action, notifications, or highlights that need a "human" touch.
- **Tertiary (Soft Beige):** The foundational surface color. Instead of pure white, this warm off-white reduces eye strain and provides a paper-like, organic feel.
- **Neutral (Deep Earth):** Used for typography and iconography to ensure high legibility while maintaining a softer contrast than pure black.

Functional colors (Success, Warning, Error) should be desaturated to align with the earthy palette.

## Typography

The typography pairings contrast the traditional authority of a serif with the modern precision of a sans-serif.

- **Headlines:** **Source Serif 4** provides an editorial, trustworthy feel. It mimics the look of high-end sustainable lifestyle magazines.
- **Body & UI Elements:** **Hanken Grotesk** is used for its exceptional legibility and contemporary geometry. Its clean lines provide a functional counterpoint to the organic serif headlines.
- **Labels:** Use uppercase for Hanken Grotesk labels with slight letter spacing to create a structured, "stamped" aesthetic reminiscent of eco-packaging labels.

## Layout & Spacing

This design system utilizes a **Fluid-Fixed Hybrid Grid**. Content is housed in a centered container with a maximum width of 1280px for desktop to ensure readability.

- **Grid:** A 12-column grid for desktop, a 6-column grid for tablet, and a 2-column grid for mobile.
- **Rhythm:** An 8px base unit drives all padding and margin decisions. 
- **Whitespace:** Emphasize "Negative Space as Luxury." Product cards and sections should have generous vertical padding (64px to 96px on desktop) to evoke a premium, unhurried browsing experience.
- **Mobile Adaption:** On mobile, margins shrink to 16px, and typography scales down according to the mobile-specific tokens to prevent text overflow.

## Elevation & Depth

Elevation in this design system is communicated through **Tonal Layers** rather than heavy shadows, maintaining a flat, sustainable "paper" aesthetic.

- **Base Layer:** The Soft Beige (`tertiary`) acts as the canvas.
- **Mid Layer:** White or slightly lighter beige surfaces are used for cards and modals to create a "stacked paper" effect.
- **Outlines:** Instead of shadows, use 1px solid borders in a very light version of the neutral Earth color (low-contrast outlines) to define interactive boundaries. 
- **Interaction:** Upon hover, an element might gain a very soft, diffused ambient shadow (low opacity, tinted with the primary green) to indicate lift without breaking the minimalist aesthetic.

## Shapes

The shape language is **Soft and Architectural**. 

- **Corners:** We use a "Soft" setting (4px to 8px) for cards and buttons. This avoids the clinical feel of sharp corners while remaining more professional and grounded than fully rounded "pill" shapes. 
- **Icons:** Icons should use a consistent 2px stroke weight with slightly rounded terminals to match the typography.
- **Imagery:** Product images should occupy full-bleed containers within their cards, emphasizing the natural textures of the subscription box contents.

## Components

- **Buttons:** Primary buttons use the Forest Green background with White text. Secondary buttons use a transparent background with a 1px Forest Green border. All buttons have a 4px (Soft) corner radius.
- **Input Fields:** Use a Soft Beige background with a bottom-border only (or a very subtle 1px outline) to mimic a physical ledger or form.
- **Cards:** Cards for subscription products should have no background fill (or a very subtle white fill) with a thin, low-contrast border. Use generous internal padding (24px).
- **Chips/Tags:** Used for "Sustainable," "Vegan," or "Local" badges. These should be pill-shaped with a light tint of the Primary Green background and Deep Earth text.
- **Progress Indicators:** For the subscription checkout flow, use a minimalist stepped indicator with Forest Green dots and thin connecting lines.
- **Community Feed:** A specific list component for "User Stories" featuring circular avatars and Source Serif 4 subheadings to emphasize the human element.