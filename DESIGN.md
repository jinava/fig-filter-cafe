---
name: Fig & Filter
colors:
  surface: '#fdf9f3'
  surface-dim: '#dddad4'
  surface-bright: '#fdf9f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ed'
  surface-container: '#f1ede7'
  surface-container-high: '#ebe8e2'
  surface-container-highest: '#e6e2dc'
  on-surface: '#1c1c18'
  on-surface-variant: '#4d444b'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f4f0ea'
  outline: '#7e747c'
  outline-variant: '#cfc3cc'
  surface-tint: '#755377'
  primary: '#331736'
  on-primary: '#ffffff'
  primary-container: '#4a2c4d'
  on-primary-container: '#ba94bb'
  inverse-primary: '#e3b9e3'
  secondary: '#7d5700'
  on-secondary: '#ffffff'
  secondary-container: '#ffc55f'
  on-secondary-container: '#755100'
  tertiary: '#1b2500'
  on-tertiary: '#ffffff'
  tertiary-container: '#303b0f'
  on-tertiary-container: '#98a66f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd6fe'
  primary-fixed-dim: '#e3b9e3'
  on-primary-fixed: '#2c1030'
  on-primary-fixed-variant: '#5b3c5e'
  secondary-fixed: '#ffdeaa'
  secondary-fixed-dim: '#f5bd58'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5f4100'
  tertiary-fixed: '#dbe9ac'
  tertiary-fixed-dim: '#bfcd92'
  on-tertiary-fixed: '#161f00'
  on-tertiary-fixed-variant: '#404b1e'
  background: '#fdf9f3'
  on-background: '#1c1c18'
  surface-variant: '#e6e2dc'
  fig-purple: '#4A2C4D'
  warm-amber: '#D9A441'
  paper-white: '#FAF6F0'
  ink-black: '#221E1F'
typography:
  display-lg:
    fontFamily: Literata
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Literata
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Literata
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-sm:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  price-tag:
    fontFamily: Literata
    fontSize: 18px
    fontWeight: '600'
    lineHeight: '1'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-padding-mobile: 20px
  container-padding-desktop: 40px
  gutter: 24px
  stack-sm: 12px
  stack-md: 32px
  stack-lg: 64px
---

## Brand & Style

The design system is built for a neighborhood café that prides itself on craft and hospitality. It balances the artisanal nature of on-site roasting and baking with a warm, plainspoken, and slightly dry-humored personality. The aesthetic is **Corporate / Modern** with a **Minimalist** lean, focusing on high-quality typography and generous whitespace to ensure clarity for both the mobile user on the street and the office manager at their desk.

The visual narrative avoids digital-native trends like glassmorphism in favor of a grounded, "ink-on-paper" feel that mirrors the physical café experience. The style emphasizes:
- **Honest Materials:** Large, high-quality photography of espresso, baked goods, and the shopfront.
- **Utility & Warmth:** A "warm off-white" base that feels more inviting than clinical white.
- **Directness:** One primary call-to-action per page, reducing cognitive load and driving intent.

## Colors

The palette is rooted in the natural tones of the café’s namesake and its products. 

- **Primary (Deep Fig Purple):** Used for headlines, primary buttons, and structural navigation. It provides a sophisticated, grounded alternative to standard black.
- **Secondary (Warm Amber):** Reserved strictly for accents—icons, dietary markers (V, VG, GF), and small graphic flourishes. It is never used for body text to maintain accessibility.
- **Background (Warm Off-White):** This serves as the primary canvas, creating a tactile, "paper-like" quality that reduces glare on mobile devices.
- **Text (Near-Black):** Used for all body copy to ensure maximum legibility against the off-white background.

## Typography

This design system uses a high-contrast typographic pairing to reflect the brand's "characterful yet plainspoken" voice.

- **Literata (Serif):** Chosen for its bookish, scholarly, and warm quality. It handles the café’s narrative elements and menu prices with authority and charm. 
- **Hanken Grotesk (Sans-Serif):** A clean, contemporary typeface used for body text, catering details, and labels. It ensures that functional information (like transit notes or ordering deadlines) remains highly readable on small screens.

**Key Rule:** Headings should be set with tight line height to emphasize the "character" of the serif, while body text requires generous leading to maintain a relaxed, "stay as long as you like" vibe.

## Layout & Spacing

The layout follows a **fluid grid** model that prioritizes mobile-first consumption.

- **Mobile (Single Column):** All content stacks vertically. Critical info (address/hours) must appear in the top 600px of the viewport.
- **Desktop (12-Column):** Max container width of 1140px.
- **The "Single CTA" Rule:** Visual hierarchy must lead to the one primary button. Spacing around the primary CTA should be at least `stack-md` to ensure it stands out.
- **Rhythm:** Use an 8px baseline grid. Vertical spacing between different sections (e.g., from "Menu Group" to "Bakery Group") should use `stack-lg` to create clear mental boundaries.

## Elevation & Depth

To maintain the "neighborhood" and "plainspoken" feel, this design system avoids complex shadows or synthetic blurs.

- **Flat Tonal Layers:** Depth is achieved through color blocks. The footer and primary buttons use the deep fig purple to anchor the page.
- **Low-Contrast Outlines:** Menu groups and catering packages are defined by subtle 1px borders in a slightly darker shade of the background color (or thin fig purple lines) rather than shadows.
- **Image Priority:** Depth is primarily introduced through photography. Use full-bleed images on the Home page and high-quality portraits on the About page to create a window into the physical space.

## Shapes

The shape language is **Soft (0.25rem)**. This provides just enough approachable warmth to the UI without feeling overly "app-like" or bubbly. 

- **Buttons:** Use `rounded-lg` (0.5rem) to make them feel tactile and distinct from other structural elements.
- **Photography:** Images should maintain sharp or very slightly softened corners (4px) to preserve their "editorial" quality.
- **Catering Cards:** Use the standard 0.25rem radius for a professional, organized appearance.

## Components

### Buttons
- **Primary:** Solid #4A2C4D (Fig Purple) with #FAF6F0 (Off-White) text. High prominence, `rounded-lg`.
- **Secondary/Plain:** Simple text links in Fig Purple with a subtle underline or a "→" glyph. Never competes with the primary CTA.

### Menu Items
- Single column on mobile.
- Price tags use `price-tag` typography, aligned right or immediately following the item name.
- **Dietary Markers (V, VG, GF):** Small amber circles or text-only tags using #D9A441.

### Catering Packages
- Desktop: Three-column layout. 
- Mobile: Stacked cards with a 1px border. 
- Must include "Price per person" in a prominent `label-caps` style.

### Input Fields (Contact Enquiry)
- Since the primary action is "opens an email," visual input fields are minimal. If used for a contact form, they should be simple underlines or soft-edged boxes with no heavy shadows.

### Cards (Founders/Packages)
- Minimalist containers. The focus is on the photograph and the Literata headline.
- Backgrounds of cards should match the page background or be slightly darker to create a subtle container.

### Shared Footer
- High-contrast section with #4A2C4D background and #FAF6F0 text. 
- Contains specific café metadata in a clean, legible stack. 
- The "Order catering" link is the primary anchor here.