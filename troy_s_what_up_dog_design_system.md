---
name: "Troy's What Up Dog — Design System"
description: "Warm, local, owner-operated mobile dog grooming and training design system for Troy's What Up Dog in Scottsdale and Phoenix, AZ."
---

## Overview

**Troy's What Up Dog** is an owner-operated mobile dog grooming and dog training service serving Scottsdale and the Phoenix, Arizona metro area. The design system captures the warmth and trustworthiness of meeting a seasoned local professional right in your driveway—never a sterile corporate pet chain.

- **Brand Personality:** Playful, friendly, cheerful, welcoming, and fun-loving—professional mobile grooming and training without feeling stuffy.
- **Creative Direction:** A modern, cartoon-inspired pet grooming brand with a retro bubble-letter personality, bright aquatic colors, and an adorable dog mascot. Every design should feel like it belongs to the same happy, welcoming world as the original logo.
- **Primary & Secondary Actions:** Every key surface leads with a high-contrast **"Call Troy"** CTA (`tel:+19282323034`, `+1 (928) 232-3034`) paired with **"Request an Appointment"** as the secondary action.
- **Brand Channels:** Website (`www.troyswhatupdog.com`), Instagram (`https://www.instagram.com/troyswhatupdog`), and Facebook (`https://www.facebook.com/troyswhatupdog/`).
- **Photography & Logo:** Anchored by the official `uploads/troy-352ebf.png` (`Troy.png`) mascot logo—included in the Component Kit (`components/logo.html`) as `header`, `badge`, and `footer` lockups—and approved photography of Troy Alwood and his mobile setup. Never distort, recolor, or crop the mascot logo; always display it on its native Deep Ocean Teal (`#176080`) backdrop or framed cleanly with white outlines.
- **Illustration Guidelines:** Use cute, expressive cartoon dogs with rounded shapes and soft edges; Sunshine Yellow (`#F4C84F`) and Warm Cream (`#F7E9A7`) for fur; Deep Ocean Teal (`#176080`) for facial details and outlines; Playful Aqua (`#62C4C5`) and Bubblegum Coral (`#E99B9A`) as accents. Avoid realistic or overly detailed animal photography as the primary graphic identity.
- **Do:** Rounded bold fonts, aqua and teal combinations, happy cartoon dogs, crisp white outlines, bright clean layouts, friendly language.
- **Avoid:** Thin typography, unrelated color palettes, aggressive or serious imagery, complicated visual effects, cluttered designs, stiff corporate language.

## Colors

The palette is built directly from the supplied logo: **Deep Ocean Teal** (`#176080`), **Playful Aqua** (`#62C4C5`), **Sunshine Yellow** (`#F4C84F`), **Warm Cream** (`#F7E9A7`), **Clean White** (`#FFFFFF`), and **Bubblegum Coral** (`#E99B9A`).

- **Recommended Color Balance:** 45% Deep Ocean Teal · 25% Playful Aqua · 15% Sunshine Yellow · 10% Warm Cream & Clean White · 5% Bubblegum Coral.
- **Brand Tokens:** `deep-ocean-teal`, `playful-aqua`, `sunshine-yellow`, `warm-cream`, `clean-white`, and `bubblegum-coral` preserve the exact brand palette.
- **Accessible UI Roles:** `light:` semantic tokens pair Deep Ocean Teal (`#176080`) with Clean White (`#FFFFFF`) for WCAG AA contrast on buttons and headers, while keeping bright, clean cream-white layouts (`#FFFDF7`).

```yaml
colors:
  deep-ocean-teal: "#176080"
  playful-aqua: "#62C4C5"
  sunshine-yellow: "#F4C84F"
  warm-cream: "#F7E9A7"
  clean-white: "#FFFFFF"
  bubblegum-coral: "#E99B9A"
  light:
    primary: "#176080"
    on-primary: "#FFFFFF"
    primary-container: "#125B81"
    on-primary-container: "#96D2FD"
    secondary: "#A04028"
    on-secondary: "#FFFFFF"
    secondary-container: "#E99B9A"
    on-secondary-container: "#4A1212"
    tertiary: "#005E60"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#62C4C5"
    on-tertiary-container: "#002B2C"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFFDF7"
    on-background: "#17252B"
    surface: "#FFFDF7"
    surface-dim: "#E8E2D0"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FCF7E3"
    surface-container: "#F7E9A7"
    surface-container-high: "#EFE3A0"
    surface-container-highest: "#E5D894"
    on-surface: "#17252B"
    surface-variant: "#DCE8EC"
    on-surface-variant: "#3D4D54"
    outline: "#62737A"
    outline-variant: "#B8C9CF"
    inverse-surface: "#176080"
    inverse-on-surface: "#FFFFFF"
    inverse-primary: "#62C4C5"
    shadow: "#000000"
    scrim: "#000000"
    brand-gold: "#6E5E00"
    on-brand-gold: "#FFFFFF"
    brand-gold-container: "#F4C84F"
    on-brand-gold-container: "#211B00"
```

## Typography

Typography channels the logo's playful bubble lettering—never thin, formal, or overly corporate:

- **Primary Font (`Fredoka` Bold 700):** Extra-bold, rounded, soft, inflated letterforms for display and section headlines, echoing the cartoon-inspired personality of the logo (paired with crisp white outlines when placed over Deep Ocean Teal).
- **Secondary Font (`Baloo 2` SemiBold 600 / Medium 500):** Rounded, friendly lettering for supporting text, service descriptions, appointment information, buttons, and social captions.
- **Monospace (`Courier Prime`):** Formats phone numbers (`+1 (928) 232-3034`) and ZIP codes cleanly.

Every display and headline level above `32px` includes a `-mobile` counterpart so mobile viewports stay balanced and legible.

```yaml
typography:
  display-lg:
    fontFamily: "Fredoka"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Fredoka"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Fredoka"
    fontSize: 38px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Fredoka"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Fredoka"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Fredoka"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Fredoka"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Baloo 2"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Baloo 2"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Baloo 2"
    fontSize: 17px
    fontWeight: 500
    lineHeight: 26px
    letterSpacing: 0.1px
  body-md:
    fontFamily: "Baloo 2"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 23px
    letterSpacing: 0.15px
  body-sm:
    fontFamily: "Baloo 2"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 19px
    letterSpacing: 0.2px
  label-lg:
    fontFamily: "Baloo 2"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Baloo 2"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Courier Prime"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first **Fluid Grid** on small viewports (`390px`–`767px`) transitioning to a **Centered Max-Width Container** (`1200px` max width, 12 columns on desktop `1024px+`, 8 columns on tablet `768px+`) with generous breathing room. Built on an `8px` base unit (`4px` half-step for tight icon/label alignment).

- **Tap Targets:** All interactive controls—especially **"Call Troy"** and **"Request an Appointment"**—maintain a minimum `48px` touch target height.
- **Mobile Action Bar:** Mobile pages reserve bottom padding (`80px`) when a compact sticky action bar is present so content is never obscured.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 56px
  page-margin: 20px
```

## Elevation & Depth

Hierarchy relies primarily on **warm tonal surface layering** (`surface` `#FFF8F3` -> `surface-container-low` `#FBF2E9` -> `surface-container` `#F5ECE4` -> `surface-container-lowest` `#FFFFFF`) paired with crisp `1px` `outline-variant` borders. Interactive cards and floating action bars use soft, warm-tinted ambient shadows (`0 4px 16px rgba(31, 27, 22, 0.08)`) rather than harsh black drop shadows.

## Shapes

Friendly, approachable geometry with generous rounded corners that echo the playful curves of Troy's logo while keeping form inputs crisp and structured. Primary CTAs (**"Call Troy"**, **"Request an Appointment"**) use pill-shaped (`full`) corners; service cards and photo frames use `lg` (`16px`) or `xl` (`24px`); form fields use `md` (`12px`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is brisk, warm, and unhurried—never bouncy or distracting. Interactive buttons and links respond immediately on hover and press, while drawers, modals, and photo lightboxes enter smoothly with an ease-out deceleration curve. All transitions respect `prefers-reduced-motion` and animate only `transform` and `opacity`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Friendly, direct, and lightly playful—written in Troy's own first-person voice as a local Scottsdale/Phoenix professional. Skip the barrage of dog puns.
- **Capitalization:** Sentence case for headings, navigation links, and form labels; Title Case for primary action CTAs (**"Call Troy"**, **"Request an Appointment"**).
- **Button & Action Labels:** Direct, outcome-focused labels: **"Call Troy"** (`+1 (928) 232-3034`), **"Request an Appointment"**, **"See My Work"**, **"Meet Troy"**.
- **Booking Clarity:** Never imply instant booking or checkout. Appointment forms must clearly state that submitting a request is not a confirmed booking (e.g., *"Request received. Troy will follow up to confirm availability."*).
- **Guardrails:** No invented prices, packages, guarantees, star ratings, client testimonials, or medical advice. Keep exact ZIP coverage and pre-launch operational notes off customer-facing copy.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-primary-disabled`, `button-secondary`, `button-tertiary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-filter-selected`, `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-error`, `input-field-icon`
- **Logo** → `@components/logo.html` — `logo-header`, `logo-badge`, `logo-footer`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`, `typography-mono`
