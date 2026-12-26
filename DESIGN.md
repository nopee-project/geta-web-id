---
version: alpha
name: PT. Geta Tech Indonesia
description: Corporate technology identity — deep navy trust, teal circuit energy, clean general-services presentation.
colors:
  primary: "#0A2540"
  primary-light: "#0D3157"
  primary-dark: "#06182B"
  secondary: "#5B7285"
  tertiary: "#00B4BE"
  tertiary-dark: "#007A82"
  accent: "#00D2DC"
  neutral: "#F4F8FA"
  surface: "#FFFFFF"
  text: "#16324A"
  border: "#DDE8EE"
  on-primary: "#FFFFFF"
  on-tertiary: "#FFFFFF"
typography:
  h1:
    fontFamily: system-ui
    fontSize: 4rem
    fontWeight: 800
    lineHeight: 1.08
    letterSpacing: "-0.02em"
  h2:
    fontFamily: system-ui
    fontSize: 2.5rem
    fontWeight: 800
    lineHeight: 1.15
  h3:
    fontFamily: system-ui
    fontSize: 1.1875rem
    fontWeight: 700
    lineHeight: 1.3
  body-md:
    fontFamily: system-ui
    fontSize: 1rem
    lineHeight: 1.6
  body-lg:
    fontFamily: system-ui
    fontSize: 1.1875rem
    lineHeight: 1.6
  label-caps:
    fontFamily: system-ui
    fontSize: 0.8125rem
    fontWeight: 700
    letterSpacing: "0.06em"
rounded:
  sm: 10px
  md: 12px
  lg: 18px
  full: 9999px
spacing:
  xs: 8px
  sm: 12px
  md: 20px
  lg: 28px
  xl: 76px
  container: 1180px
components:
  button-primary:
    backgroundColor: "{colors.tertiary-dark}"
    textColor: "{colors.on-tertiary}"
    rounded: "{rounded.md}"
    padding: 14px
  button-primary-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
  button-ghost:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: 14px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.lg}"
    padding: 26px
  card-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: 28px
  chip:
    backgroundColor: "{colors.primary-light}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    padding: 8px
  header:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    padding: 12px
  footer:
    backgroundColor: "{colors.primary-dark}"
    textColor: "{colors.on-primary}"
    padding: 28px
  section-alt:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.text}"
    padding: 76px
  label-accent:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.accent}"
    typography: "{typography.label-caps}"
  divider:
    backgroundColor: "{colors.border}"
    height: 1px
---

## Overview

PT. Geta Tech Indonesia is a general-services technology company: software,
IoT, smart systems, construction and integrated services. Parking is one
equal service, never the whole identity. The visual voice is corporate and
capable — deep navy for trust, teal/cyan circuit energy for technology —
graphical and human, never generic AI-template looking. Realistic imagery
uses Asian/local people only.

The logo is Circuit G: the open G is Geta and an open gate (access,
openness, growth); the circuit trace and nodes are technology, IoT and
connected systems; the teal bar is forward movement and progress.

## Colors

- **Primary (#0A2540):** Navy. Headers, hero, headlines, dark cards.
  Trust and corporate weight.
- **Primary light (#0D3157):** Gradient partner for navy surfaces, hero
  and contact sections run primary → primary-light at 135deg.
- **Primary dark (#06182B):** Footer only.
- **Tertiary (#00B4BE):** Teal. The interaction color — primary buttons,
  selected language toggle, location labels. Use sparingly.
- **Accent (#00D2DC):** Cyan. Highlights on dark surfaces only: hero
  keyword, nav hover, role labels, website address. Never body text on white.
- **Text (#16324A) / Secondary (#5B7285):** Body text / muted supporting
  text on light surfaces.
- **Neutral (#F4F8FA):** Alternating section background.
- **Border (#DDE8EE):** Card borders on white.

## Typography

System sans stack everywhere (`system-ui, -apple-system, "Segoe UI", Roboto,
Arial`) — fast, native, no webfont dependency. Hierarchy by size and weight:
h1 clamp 36–64px, h2 clamp 28–40px, body 15–19px, line-height 1.6.
Small uppercase labels (location, role) use label-caps with 0.06–0.08em
tracking. Readability beats compactness; body text in documents ~13pt minimum.

## Layout

Container max-width 1180px, side padding 20px. Sections 76px vertical
padding, alternating white / neutral background. Card grids:
`repeat(auto-fit, minmax(250px, 1fr))`, 20px gap, one row per item on
mobile. Mobile-first: below 760px hide nav links, keep logo + language
toggle, hero padding 60px. Think finger, not mouse — tap targets generous.

## Elevation & Depth

Flat with one soft shadow: cards `0 4px 18px rgba(10,37,64,0.05)`.
Depth on dark sections comes from the navy gradient plus a radial teal
glow, not shadows. Sticky header at 97% navy opacity.

## Shapes

Rounded and friendly but corporate: cards 18px radius, buttons 12px,
logo plate 10px, chips and language toggle fully pill. No sharp corners
on interactive elements.

## Components

- `button-primary` is the only high-emphasis action per screen; pair with
  `button-ghost` (transparent, 2px white-55 border) on dark surfaces.
- `card` is the default light surface: white, 1px border, soft shadow,
  icon 34px, h3 navy, body secondary.
- `card-dark` for people/management: navy gradient, cyan label-caps role,
  white name.
- `chip` for service keywords on the hero: pill, white-27 border,
  pale cyan text.
- Language toggle ID/EN pill in header; selected state tertiary teal.

## Do's and Don'ts

- **Do** keep general services as the focus; parking is one equal service.
- **Do** use token references (`{colors.primary}`) in component definitions.
- **Do** use the dark-background Circuit G logo variant (white/teal, transparent) on navy — never a white plate/box behind the logo. Header logo large, ~76px tall, cropped tight.
- **Don't** introduce colors outside this palette — extend the palette first.
- **Don't** use accent cyan for body text on white (contrast).
- **Don't** use stock imagery with non-local/non-Asian people; crystal-ice
  factory imagery, never block ice; parking gate exactly one barrier arm.
- **Don't** invent contact details, clients, numbers, or results.
- **Don't** nest component variants; `button-primary-hover` is a sibling.
