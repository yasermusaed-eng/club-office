---
name: Al-Moghlouth Certified Translation Office (مكتب المغلوث للترجمة المعتمدة)
description: Warm parchment-and-gold editorial landing page for a 30-year certified Arabic/English translation office in Al-Ahsa, Saudi Arabia, with bilingual RTL/LTR support and light/dark themes.
colors:
  gold-primary: "#a07828"
  gold-light: "#c9a84c"
  gold-dark: "#7a5a18"
  gold-pale: "#f0e0b0"
  parchment-bg: "#f7f3ec"
  linen-surface: "#ede8df"
  sand-card: "#e4ddd1"
  travertine-elevated: "#d6cfc0"
  espresso-ink: "#2c2416"
  taupe-muted: "#7a6e5e"
  dark-charcoal-bg: "#0e0e0e"
  dark-onyx-surface: "#161616"
  dark-slate-card: "#1e1e1e"
  dark-graphite-elevated: "#272727"
  dark-bone-ink: "#f0ece4"
  dark-ash-muted: "#999999"
  dark-gold-primary: "#c9a84c"
  dark-gold-light: "#e8c96e"
  dark-gold-dark: "#8b6914"
  whatsapp-green: "#25D366"
  whatsapp-green-hover: "#1ebe5d"
  pure-white: "#ffffff"
typography:
  display:
    fontFamily: "Playfair Display, serif"
    fontSize: "clamp(8rem, 12vw, 13rem)"
    fontWeight: 900
    lineHeight: 0.85
    letterSpacing: "0em"
  headline:
    fontFamily: "Tajawal, sans-serif"
    fontSize: "clamp(2rem, 3vw, 2.8rem)"
    fontWeight: 800
    lineHeight: 1.25
    letterSpacing: "0em"
  title:
    fontFamily: "Tajawal, sans-serif"
    fontSize: "1.05rem"
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: "0em"
  body:
    fontFamily: "Tajawal, sans-serif"
    fontSize: "0.97rem"
    fontWeight: 400
    lineHeight: 1.85
    letterSpacing: "0em"
  label:
    fontFamily: "Tajawal, sans-serif"
    fontSize: "0.78rem"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "3px"
rounded:
  none: "0px"
  xs: "3px"
  md: "12px"
  lg: "16px"
  xl: "20px"
  pill: "50px"
  full: "50%"
spacing:
  container-x: "16px"
  section-sm: "60px"
  section-lg: "110px"
  stats-sm: "40px"
  stats-lg: "64px"
  card-pad-sm: "22px"
  card-pad-lg: "28px"
  control-gap: "8px"
components:
  button-primary:
    backgroundColor: "{colors.gold-primary}"
    textColor: "{colors.parchment-bg}"
    rounded: "{rounded.pill}"
    padding: "15px 28px"
  button-primary-hover:
    backgroundColor: "{colors.gold-dark}"
    textColor: "{colors.parchment-bg}"
  button-outline:
    backgroundColor: "transparent"
    textColor: "{colors.gold-primary}"
    rounded: "{rounded.pill}"
    padding: "15px 28px"
  button-outline-hover:
    backgroundColor: "rgba(160, 120, 40, 0.08)"
    textColor: "{colors.gold-primary}"
  ctrl-btn:
    backgroundColor: "transparent"
    textColor: "{colors.gold-primary}"
    rounded: "{rounded.full}"
    width: "36px"
    height: "36px"
  ctrl-btn-hover:
    backgroundColor: "{colors.gold-primary}"
    textColor: "{colors.pure-white}"
  card-surface:
    backgroundColor: "{colors.sand-card}"
    textColor: "{colors.espresso-ink}"
    rounded: "{rounded.lg}"
    padding: "22px 18px"
  input-field:
    backgroundColor: "{colors.sand-card}"
    textColor: "{colors.espresso-ink}"
    rounded: "{rounded.pill}"
    padding: "13px 18px"
  chip:
    backgroundColor: "rgba(160, 120, 40, 0.08)"
    textColor: "{colors.gold-dark}"
    rounded: "{rounded.pill}"
    padding: "6px 12px"
---

# Design System: Al-Moghlouth Certified Translation Office

## Overview

**Creative North Star: "The Heritage Gold Ledger"**

This system expresses 30 years of certified legal, medical, academic, and official translation authority in Al-Ahsa, Saudi Arabia. The default light experience pairs warm parchment and linen neutrals (`#f7f3ec` and `#ede8df`) with deep espresso ink (`#2c2416`) and antique metallic gold (`#a07828` / `#c9a84c`), accented by high-contrast serif numerals (`Playfair Display`) for heritage milestones ("30") and clean geometric Arabic/Latin UI typography (`Tajawal`).

A full dark theme (`body.dark`) shifts the parchment canvas to deep obsidian (`#0e0e0e`) and onyx (`#161616`) with warm bone text (`#f0ece4`) and brighter champagne gold (`#c9a84c` / `#e8c96e`). Bilingual switching (`body.en`) mirrors directional borders, text alignment, and `dir="rtl"` / `dir="ltr"` across Arabic and English.

**Key Characteristics:**
- Warm cream-and-gold editorial palette with an inverted obsidian-and-champagne dark mode
- Dual-script pairing: `Tajawal` for Arabic/English UI and body copy, `Playfair Display` strictly for display numerals and monogram accents
- Mobile-first single-page layout scaling cleanly at `640px` and `1024px`
- Pill-shaped CTAs and inputs (`50px` radius), circular icon controls (`50%`), and gently rounded content cards (`12px`–`20px`)
- Fine `1px` translucent gold borders (`rgba(160, 120, 40, 0.12–0.40)`) paired with soft gold hover glows

## Colors

The palette is organized around antique gold metallic tones layered over warm parchment surfaces in light mode, or deep charcoal surfaces in dark mode.

### Primary
- **Warm Antique Gold** (`--gold`): Light mode primary brand color (`#a07828`), shifting to **Champagne Gold** (`#c9a84c`) in dark mode. Used for tags, highlight spans (`.gold`), icons, borders, active indicators, and scrollbar thumbs.
- **Bright Champagne Gold** (`--gold-lt`): Light mode gradient peak (`#c9a84c`), shifting to **Sunlit Gold** (`#e8c96e`) in dark mode. Used for metallic gradient text stops (`.pre-num`, `.hero-30`), hover fills (`#btt:hover`), and stat suffixes.
- **Deep Bronze Gold** (`--gold-dk`): Light mode dark gold (`#7a5a18`), shifting to **Antique Brass** (`#8b6914`) in dark mode. Used for gradient button bases (`.btn-primary`, `.submit-btn`, `.side-cta`, `.about-badge`, `.test-ava`), `.hero-years`, and `.chip` text.
- **Pale Parchment Gold** (`--gold-pale`): Defined in `:root` (`#f0e0b0`) as the softest tint in the gold ramp.

### Secondary
- **WhatsApp Green** (`#25D366`, hover `#1ebe5d`): Dedicated exclusively to the floating WhatsApp action button (`.wa-btn`) with `#ffffff` icon and `rgba(37, 211, 102, 0.4)` shadow.

### Neutral
- **Parchment Canvas** (`--black`): Primary page background (`#f7f3ec` light / `#0e0e0e` dark). Also used as inverse button text color on solid gold buttons.
- **Alabaster Linen** (`--dark`): Alternating section band background (`#ede8df` light / `#161616` dark) for Services, Why Us, Testimonials, and Footer.
- **Sand Stone** (`--dark2`): Elevated card, form input, select, textarea, and toast background (`#e4ddd1` light / `#1e1e1e` dark).
- **Muted Travertine** (`--dark3`): Tertiary neutral token (`#d6cfc0` light / `#272727` dark).
- **Espresso Ink** (`--white`): Primary body copy and heading ink (`#2c2416` light / `#f0ece4` dark).
- **Warm Taupe** (`--muted`): Secondary copy, subtitles, labels, and footer links (`#7a6e5e` light / `#999999` dark).
- **Translucent Gold Borders & Tints**: Built from `rgba(160, 120, 40, ...)` across opacities `0.04` to `0.40` for hairlines, icon wells, radial hero glow (`0.12`), and sticky nav blur (`rgba(247, 243, 236, 0.97)` light / `rgba(14, 14, 14, 0.96)` dark).
- **Observed Hardcoded Light-Mode Alphas**: `.about-text p` and `.test-text` currently use `rgba(44, 36, 22, 0.68)`, placeholders use `rgba(44, 36, 22, 0.35)`, and `.footer-bottom` border uses `rgba(44, 36, 22, 0.12)`.

### Named Rules
**The Brand Preservation Rule.** Existing colors, fonts, logo artwork, and branding are immutable. The sole permitted color override is replacing hard-to-read dark gold text in dark mode with crisp white (`#ffffff` / `var(--white)`) for legibility.

## Typography

**Body & UI Font:** `Tajawal`, sans-serif (Google Fonts weights `300, 400, 500, 700, 800, 900`)
**Display Numeral Font:** `Playfair Display`, serif (Google Fonts weights `700, 900`)
**Icon Font:** Font Awesome `6.5.0` (`fa-solid`, `fa-brands`)

**Character:** `Tajawal` handles both Arabic (`dir="rtl"`) and English (`dir="ltr"`) copy with clear geometric warmth, while `Playfair Display` provides classic editorial gravitas for milestone numbers (`30`, `5000+`, `98%`), step/service indices (`01`–`06`), and quotation ornaments.

### Hierarchy
- **Display Milestone (`30` / Preloader)** (`900`, `clamp(5.5rem, 22vw, 8rem)` mobile / `clamp(6rem, 18vw, 9rem)` tablet / `clamp(8rem, 12vw, 13rem)` desktop, `line-height: 0.85`): Metallic gold gradient text reserved for `.hero-30` and `.pre-num` (`5rem`).
- **Hero & Section Headlines** (`800`, `1.55rem`–`1.9rem` mobile / `clamp(1.8rem, 3vw, 2.8rem)` desktop, `line-height: 1.25`–`1.35`): High-impact headings (`.hero-title`, `.sec-title`) with key phrases highlighted in `var(--gold)`.
- **Numeric Stat Figures** (`900`, `2.2rem` mobile / `clamp(2.4rem, 3.5vw, 3.4rem)` desktop, `line-height: 1`): `Playfair Display` counters in `#stats` and `.why-card-num` (`1.9rem`).
- **Card & Step Titles** (`700`, `0.9rem`–`1.05rem`): Service titles (`.svc-title`), language names (`.lang-name`), step titles (`.step-title`), and footer column headings (`.f-col h4`).
- **Body & Subtitles** (`400`, `0.88rem`–`1.05rem`, `line-height: 1.8`–`1.95`): Section subtitles (`.sec-sub`, max-width `540px`), hero subtitle (`.hero-sub`), and narrative paragraphs.
- **Labels & Eyebrows** (`500`, `0.72rem`–`0.78rem`, `letter-spacing: 3px`–`4px`, `text-transform: uppercase`): `.tag` section badges and `.hero-eyebrow` lines.

## Layout

Mobile-first single-page vertical rhythm contained within `.container` (`max-width: 1200px`, `padding: 0 16px`, centered).

- **Breakpoints:**
  - Base (`< 640px`): Single-column grids (`#services`, `#about`, `#why`, `#testimonials`, `#contact`, `footer`), 2-column grids for `#stats` (`1fr 1fr`), `#languages` (`repeat(2, 1fr)`), `.why-cards` (`1fr 1fr`), and `#how .steps` (`1fr 1fr`).
  - Tablet (`min-width: 640px`): Hero buttons become inline row; `#services` shifts to 2 columns; `#testimonials` constrains single column to `max-width: 560px`; `.form-row` and `footer-grid` expand to 2 columns; `.footer-bottom` becomes horizontal.
  - Desktop (`min-width: 1024px`): Section vertical padding scales from `60px` to `110px` (`#stats` from `40px` to `64px`); `#stats`, `#how .steps` expand to 4 columns (with connecting gold gradient line across `.steps::before`); `#services` and `#testimonials` expand to 3 columns; `#about` and `#why` split `1fr 1fr`; `#contact` splits `1fr 1.4fr`; `footer-grid` splits `1.8fr 1fr 1fr`.
- **RTL / LTR Mirroring (`body.en`):** Switching to English sets `<html lang="en" dir="ltr">` and flips border accents (`border-right` → `border-left` on `.about-point`, `.why-item`, `.side-menu ul a`) and form text alignment (`text-align: right` → `left`).
- **Fixed Layers:** Full-screen particle canvas (`#pcanvas`, `opacity: 0.35`, `pointer-events: none`), fixed 7% watermark logo (`body::before`, centered `55% auto`), fixed top navbar (`#nav`), floating WhatsApp (`bottom: 32px; left: 80px`), and back-to-top (`#btt`, `bottom: 32px; left: 24px`).

## Elevation & Depth

Surfaces rely primarily on **tonal layering** (`--black` → `--dark` → `--dark2`) and **1px translucent gold borders** rather than heavy drop shadows. Shadows appear only on floating chrome, active drawers, and hover elevation states.

### Shadow Vocabulary
- **Scrolled Navbar:** `box-shadow: 0 4px 20px rgba(160, 120, 40, 0.15)` paired with `backdrop-filter: blur(20px)`.
- **Slide-out Drawer (`.side-menu`):** `box-shadow: -10px 0 40px rgba(0, 0, 0, 0.1)` with `rgba(0, 0, 0, 0.35)` + `blur(3px)` backdrop overlay.
- **Gold CTA Hover Glow:** `0 12px 36px rgba(160, 120, 40, 0.4)` (`.btn-primary:hover`), `0 10px 32px rgba(160, 120, 40, 0.4)` (`.submit-btn:hover`), `0 8px 24px rgba(160, 120, 40, 0.4)` (`.side-cta:hover`), `0 0 24px rgba(160, 120, 40, 0.4)` (`.step:hover .step-circle`).
- **WhatsApp FAB (`.wa-btn`):** `box-shadow: 0 4px 16px rgba(37, 211, 102, 0.4)`.

## Shapes

A clear three-tier radius hierarchy separates interactive actions, content containers, and badges:
- **Full Circles (`50%`):** Brand logo medallions (`.logo-img`, `.hero-logo-img`), header utility buttons (`.ctrl-btn`), drawer close (`.side-close`), floating WhatsApp & back-to-top buttons, step circles (`.step-circle`, `.step-num`), testimonial avatars (`.test-ava`), social icon buttons (`.soc-btn`), and hero orbital rings.
- **Full Pills (`50px`):** Primary & outline buttons (`.btn-primary`, `.btn-outline`, `.submit-btn`, `.side-cta`), credential chips (`.chip`), single-line form inputs & selects (`.fg input`, `.fg select`), and toast notifications (`#toast`).
- **Rounded Cards (`12px`–`20px`):** Standard cards and textareas (`16px` on `.svc`, `.lang-card`, `.why-card`, `.test-card`, `.info-item`, `.fg textarea`), nested icon boxes and badges (`12px` on `.svc-icon`, `.about-point-icon`, `.info-icon`, `.about-badge`), and the About showcase frame (`20px` on `.about-box`).
- **Sharp Grid Cells (`0px`):** `.stat` tiles inside `.stats-grid` use `border-radius: 0` separated by `1px` gold hairlines.

## Components

### Buttons
- **Shape:** Full pill (`50px`) for text CTAs; circle (`50%`) for icon-only actions.
- **Primary (`.btn-primary`, `.submit-btn`, `.side-cta`):** Gradient from `--gold-dk` (`#7a5a18`) to `--gold` (`#a07828`), text in `--black` (`#f7f3ec`), padding `15px 28px`, bold `700` weight. Hover translates `-2px` vertically with `0 12px 36px rgba(160, 120, 40, 0.4)` glow.
- **Outline (`.btn-outline`):** `1px solid var(--gold)`, text in `var(--gold)`, transparent fill; hover fills `rgba(160, 120, 40, 0.08)` and lifts `-2px`.
- **Navbar Controls (`.ctrl-btn`):** `36px × 36px` circle, `1px solid rgba(160, 120, 40, 0.4)`, text `var(--gold)`. Hover fills `var(--gold)` with `#fff` text.

### Chips (`.chip`)
- **Style:** Pill (`50px`), `rgba(160, 120, 40, 0.08)` background, `1px solid rgba(160, 120, 40, 0.25)` border, `var(--gold-dk)` text, `6px 12px` padding, `0.82rem` font size.

### Cards (`.svc`, `.lang-card`, `.why-card`, `.test-card`, `.info-item`)
- **Corner Style:** `16px` radius.
- **Background:** `var(--dark2)` (or `var(--black)` for `.svc` over `#services` `var(--dark)` ground).
- **Border:** `1px solid rgba(160, 120, 40, 0.12–0.14)`.
- **Hover Behavior:** Border intensifies to `var(--gold)` / `rgba(160, 120, 40, 0.4)` and card lifts `translateY(-4px)` (`.lang-card`, `.why-card`, `.test-card`), while `.svc` widens its accent underline `.svc-line` from `32px` to `64px` and flips `.svc-icon` to solid gold.

### Inputs & Form Controls (`.fg input`, `.fg select`, `.fg textarea`)
- **Style:** `var(--dark2)` fill, `1px solid rgba(160, 120, 40, 0.18)`, `13px 18px` padding, `Tajawal` `0.95rem`, `50px` radius (`16px` on `textarea`).
- **Focus:** Border shifts to `var(--gold)`.

### Navigation (`#nav` & `#sideMenu`)
- **Navbar:** Fixed full-width bar (`padding: 14px 0` mobile / `18px 0` desktop) with hamburger toggle, centered circular logo (`58px` mobile / `68px` desktop), and right-side language (`EN`/`AR`) + theme (`moon`/`sun`) circular buttons. Adds frosted backdrop and gold hairline on scroll (`.scrolled`).
- **Side Drawer:** `300px` wide slide-in drawer (`right: -320px` → `0` when `.open`), `var(--black)` background, `70px 28px 36px` padding, with `36px` circular close button and vertical section links.

### Signature Components
- **Preloader Intro (`#pre`):** Full-viewport `var(--black)` overlay (`z-index: 9999`) displaying `Playfair Display` gradient `30`, office subtitle, and `160px × 2px` animated gold progress bar (`1.4s`), fading out at `1.5s`.
- **Hero Concentric Rings (`.ring1`, `.ring2`, `.ring3`) & Particle Canvas (`#pcanvas`):** Three slow-rotating circular gold hairline rings behind the hero content paired with floating gold canvas particles.

## Do's and Don'ts

### Do:
- **Do** preserve all existing colors, fonts (`Tajawal` and `Playfair Display`), logo artwork, and branding verbatim.
- **Do** switch hard-to-read dark gold text (`--gold-dk` / low-contrast gold text) to white in dark mode (`body.dark`) when legibility requires it.
- **Do** ensure every layout, spacing, or functional update works across mobile (`390px`) and desktop (`1024px+`), Arabic (`dir="rtl"`) and English (`dir="ltr"`), and light and dark modes.
- **Do** keep `1px` gold borders and pill/rounded radius consistency (`50px` buttons/inputs, `16px` cards, `50%` circles).

### Don't:
- **Don't** introduce unrequested colors, fonts, gradients, new sections, redesigns, or rewritten copy.
- **Don't** hardcode light-mode text or placeholder alphas (such as `rgba(44, 36, 22, ...)`) without corresponding `body.dark` overrides when touching dark-mode readability.
- **Don't** alter logo artwork (`logo.png`, `logo2.png`, or embedded logo images).
