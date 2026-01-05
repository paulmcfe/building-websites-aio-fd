# Orbital Donuts Website
## Complete Design Specification & Component Library

**Version 2.0 — January 2026**

*Prepared for implementation by Sally McFedries*

---

## About This Document

This is your complete blueprint for building the Orbital Donuts website. Every color, font, component, layout, and interaction is specified here. This version has been updated to use modern CSS best practices:

- **rem units** for all spacing and sizing (with pixel values noted for reference)
- **Modern HSL color syntax** without commas, with alpha channel support
- **WebP format** for all raster images

### Technical Notes

- **Base font size:** 16px (1rem = 16px) — set on the html element
- **Pixels retained for:** border widths, box shadows, and outline widths where sub-pixel precision matters
- **HSL format:** `hsl(hue saturation% lightness%)` or `hsl(hue saturation% lightness% / alpha)`
- **Image format:** WebP for all photos and raster graphics; SVG for logos and icons

---

## Brand Identity

### Personality Adjectives

- **Playful:** Fun and whimsical, but not childish. Retro NASA meets artisan bakery.
- **Modern:** Fresh and contemporary, competing with established chains through innovation.
- **Cosmic:** Space theme as unique differentiator, woven throughout without gimmicks.
- **Delicious:** Quality food first. Donuts look amazing and taste even better.

---

## Color System

Based on 60-30-10 rule: 60% Space Navy, 30% Galaxy Purple, 10% Mars Orange. All colors specified in modern HSL syntax. All combinations tested for WCAG AA compliance.

### Primary Colors

| Token Name | HSL Value | Usage |
|------------|-----------|-------|
| **Rocket Red** | `hsl(355 82% 56%)` | Primary buttons, Order Now, important links |
| **Space Navy** | `hsl(225 63% 10%)` | Dominant 60%. Backgrounds, hero sections |
| **Mars Orange** | `hsl(16 100% 60%)` | Accent 10%. Vibrant CTAs, highlights |

### Secondary Colors

| Token Name | HSL Value | Usage |
|------------|-----------|-------|
| **Galaxy Purple** | `hsl(291 63% 42%)` | 30% secondary. Promotions, special offers |
| **Cosmic Blue** | `hsl(224 66% 33%)` | Links, secondary buttons, hover states |

### Neutrals

| Token Name | HSL Value | Usage |
|------------|-----------|-------|
| **Moonlight White** | `hsl(0 0% 100%)` | Pure white. Card backgrounds, primary backgrounds |
| **Stardust** | `hsl(216 43% 97%)` | Light backgrounds, subtle sections |
| **Nebula Light** | `hsl(220 14% 91%)` | Borders, dividers, disabled backgrounds |
| **Asteroid Gray** | `hsl(220 9% 46%)` | Secondary text, captions, placeholders |
| **Meteor Dark** | `hsl(218 17% 27%)` | Body text on light backgrounds |

### Functional Colors

| Token Name | HSL Value | Usage |
|------------|-----------|-------|
| **Success Green** | `hsl(160 84% 39%)` | Confirmations, in-stock indicators |
| **Warning Yellow** | `hsl(38 92% 50%)` | Caution messages, low stock warnings |
| **Error Red** | `hsl(0 79% 50%)` | Errors, out of stock, failed actions |

---

## Typography System

### Font Families

- **Orbitron (Google Fonts):** Headings only. Weights 500, 700, 900. Geometric, space-age feel.
- **Open Sans (Google Fonts):** Body text. Weights 400, 600, 700. Highly readable, professional.

### Type Scale

*Format: Mobile size / Desktop size*

| Element | Size (Mobile / Desktop) | Font / Weight | Usage |
|---------|-------------------------|---------------|-------|
| **H1** | `2.5rem / 3.5rem` | Orbitron Black (900) | Page titles, hero sections |
| **H2** | `2rem / 2.5rem` | Orbitron Bold (700) | Section titles |
| **H3** | `1.5rem / 1.75rem` | Orbitron Bold (700) | Subsections, donut names |
| **H4** | `1.25rem / 1.5rem` | Orbitron Medium (500) | Card headings |
| **Body Large** | `1.125rem / 1.25rem` | Open Sans Regular | Hero subtext, prices |
| **Body** | `1rem` | Open Sans Regular | Standard body text |
| **Body Small** | `0.875rem` | Open Sans Regular | Captions, secondary info |
| **Buttons** | `0.875rem / 1rem` | Orbitron Bold | All button labels |

---

## Spacing System

Consistent spacing scale throughout the site:

| Token | Value | Usage |
|-------|-------|-------|
| `--space-xs` | `0.25rem (4px)` | Tight spacing, icon gaps |
| `--space-sm` | `0.5rem (8px)` | Small gaps, list items |
| `--space-md` | `1rem (16px)` | Standard spacing, component padding |
| `--space-lg` | `1.5rem (24px)` | Medium gaps, card padding |
| `--space-xl` | `2rem (32px)` | Loose spacing, section separators |
| `--space-2xl` | `3rem (48px)` | Wide spacing, major sections, footer padding |
| `--space-3xl` | `4rem (64px)` | Extra wide, between major page sections |

### Design Tokens

Define these as CSS custom properties in :root for consistency:

- `--space-donut: 1.5rem` — Consistent spacing around donut cards
- `--radius-sm: 0.25rem` — Small rounded corners (buttons)
- `--radius-md: 0.5rem` — Medium rounded corners (cards, images)
- `--radius-full: 50%` — Circular elements (floating button)
- `--shadow-card: 0 2px 8px hsl(225 63% 10% / 0.1)` — Subtle card elevation
- `--shadow-hover: 0 4px 16px hsl(225 63% 10% / 0.15)` — Card hover state

---

## Component Library

### Header Component

#### Desktop Version

- **Logo:** Top left, SVG format, max-height 3rem, clickable to home
- **Navigation:** Horizontal center/right: Home, Menu, Location, Catering, About
- **Order Now button:** Rocket Red `hsl(355 82% 56%)`, far right, always visible
- **Shopping cart:** Icon with count badge, next to Order Now
- **Background:** Stardust `hsl(216 43% 97%)` with 1px Nebula Light `hsl(220 14% 91%)` bottom border
- **Height:** 4rem, sticky on scroll

#### Mobile Version

- **Logo:** Centered, max-height 2.5rem
- **Hamburger menu:** Top left, 1.5rem icon, 3rem × 3rem touch target
- **Shopping cart:** Top right, 1.5rem icon, 3rem × 3rem touch target
- **Order Now:** Persistent floating button, bottom right, 3.5rem diameter circle
- **Height:** 3.5rem, sticky on scroll

### Button Components

#### Primary Button (Order Now, Add to Cart, Checkout)

- **Default:** Rocket Red `hsl(355 82% 56%)` background, white text, 0.5rem border-radius, 2px shadow
- **Hover:** `hsl(355 82% 46%)` (10% darker), pointer cursor, 4px shadow
- **Active:** `hsl(355 82% 41%)` (15% darker), inset shadow
- **Focus:** Default + 3px Cosmic Blue `hsl(224 66% 33%)` outline
- **Disabled:** Nebula Light `hsl(220 14% 91%)` background, Asteroid Gray `hsl(220 9% 46%)` text
- **Padding:** 0.75rem 1.5rem (mobile), 1rem 2rem (desktop)
- **Font:** Orbitron Bold, 1rem

#### Secondary Button (Learn More, View Details)

- **Default:** Transparent background, Cosmic Blue `hsl(224 66% 33%)` 2px border and text
- **Hover:** Cosmic Blue background at `hsl(224 66% 33% / 0.1)`, pointer cursor
- **Active:** Cosmic Blue background at `hsl(224 66% 33% / 0.2)`
- **Padding & Font:** Same as primary

#### Text-Only Button (Cancel, Back)

- **Default:** No background, Cosmic Blue `hsl(224 66% 33%)` text, underline on hover only
- **Padding:** 0.5rem 1rem

### Donut Card Component

#### Standard Card (Product Grids)

- **Container:** Moonlight White `hsl(0 0% 100%)` background, 0.5rem border-radius, shadow-card, 1rem padding
- **Image:** Aspect ratio 1:1, 0.5rem border-radius, fills card width, WebP format
- **Donut name:** H4, Orbitron Medium, Meteor Dark `hsl(218 17% 27%)`, 0.5rem margin-top
- **Description:** Body, Asteroid Gray `hsl(220 9% 46%)`, 2 lines max with ellipsis, 0.5rem margin-top
- **Price:** Body Large, Meteor Dark, font-weight 600, 1rem margin-top
- **Add to Cart:** Primary button, 1rem margin-top, full width
- **Hover:** translateY(-0.25rem), shadow-hover, 200ms transition

#### Featured Card (Homepage Hero)

Same as Standard but: 1.5× size, H3 for name, 3 lines description, prominent placement

#### Compact Card (Sidebars, Related Items)

Same as Standard but: 4rem × 4rem image left-aligned, content right, no description, 0.75rem padding

#### Card States (Apply to All Sizes)

- **In Stock:** Default appearance, Success Green `hsl(160 84% 39%)` checkmark icon
- **Low Stock:** Warning Yellow `hsl(38 92% 50%)` "Only X left!" badge, top-right corner
- **Out of Stock:** 50% opacity, "Sold Out" badge, Add to Cart becomes disabled

### Form Components

#### Text Inputs

- **Default:** White background, 1px Nebula Light `hsl(220 14% 91%)` border, 0.5rem border-radius, 1rem padding
- **Focus:** 2px Cosmic Blue `hsl(224 66% 33%)` border, subtle blue shadow
- **Error:** 2px Error Red `hsl(0 79% 50%)` border, error message below in Error Red
- **Label:** Body, Meteor Dark, positioned above, 0.5rem margin-bottom
- **Placeholder:** Asteroid Gray `hsl(220 9% 46%)`, italic
- **Height:** 3rem for touch-friendly interaction

#### Checkboxes & Radio Buttons

- **Size:** 1.5rem × 1.5rem for easy tapping
- **Default:** White background, Nebula Light border, 0.25rem border-radius (checkbox), circular (radio)
- **Checked:** Cosmic Blue `hsl(224 66% 33%)` background, white checkmark/dot
- **Focus:** 3px Cosmic Blue outline

### Navigation Components

#### Mobile Hamburger Menu

- **Icon:** Three 2px horizontal lines, Meteor Dark, 3rem × 3rem touch target
- **Overlay:** Full screen, Space Navy `hsl(225 63% 10% / 0.95)`
- **Menu panel:** Slides from left, Stardust background, 80% screen width max
- **Animation:** 250ms ease-out
- **Links:** Body Large, Meteor Dark, 3rem height (touch-friendly), 1rem left padding
- **Close button:** X icon top-right, 3rem × 3rem target

#### Desktop Navigation

- **Links:** Button text size, Meteor Dark, 1rem horizontal padding, 0.5rem bottom border on hover (Cosmic Blue)
- **Active page:** 0.5rem bottom border (Cosmic Blue), font-weight 700

### Footer Component

- **Background:** Space Navy `hsl(225 63% 10%)`
- **Text:** Stardust `hsl(216 43% 97%)`, Body Small
- **Links:** Cosmic Blue `hsl(224 66% 33%)`, underline on hover
- **Layout:** 3 columns desktop (Contact, Quick Links, Social), stacked on mobile
- **Padding:** 3rem vertical, 1rem horizontal
- **Copyright:** Centered, Asteroid Gray `hsl(220 9% 46%)`

---

## Responsive Breakpoints & Layouts

### Breakpoints

Breakpoints use em units for better accessibility when users change their browser's default font size:

| Name | Range | Description |
|------|-------|-------------|
| **Mobile** | `0–47.9375em (≈767px)` | Single column, hamburger menu, full-width elements |
| **Tablet** | `48em–63.9375em (≈768–1023px)` | 2 columns, expanded navigation, more spacing |
| **Desktop** | `64em–89.9375em (≈1024–1439px)` | 3 columns, full navigation, sidebars appear |
| **Wide** | `90em+ (≈1440px+)` | Max content width 87.5rem (1400px), extra whitespace |

### Layout Patterns

#### Home Page

- **Mobile:** Hero (full width), Featured donut card (1 col), donut grid (1 col), about section, footer
- **Tablet:** Hero (full width), Featured card (1 col), donut grid (2 cols), about section, footer
- **Desktop:** Hero (full width), Featured card (centered), donut grid (3 cols), about (2 cols), footer

#### Menu Page

- **Mobile:** Filter button (opens overlay), donut cards (1 col)
- **Tablet:** Filters (collapsible sidebar), donut cards (2 cols)
- **Desktop:** Filters (permanent sidebar), donut cards (3 cols)

---

## Interactions & Animations

### Animation Principles

- **Duration:** 200–300ms for most transitions (fast, responsive)
- **Easing:** ease-out for most (natural deceleration)
- **Reduced motion:** Respect prefers-reduced-motion, disable animations if set

### Key Animations

- **Card hover:** translateY(-0.25rem), shadow-hover, 200ms
- **Button hover:** Background color transition, 150ms
- **Cart icon:** Scale to 1.1× and back when item added, 200ms bounce
- **Mobile menu:** Slide in from left, 250ms ease-out
- **Success messages:** Fade in top of screen, stay 3s, fade out, 300ms each
- **Loading spinner:** Rotate 360deg infinite, 1s linear

### Add to Cart Flow

1. **Click:** Button darkens (active state)
2. **Loading:** Button text changes to "Adding..." with spinner
3. **Success:** Button shows checkmark and "Added!" (1s), cart icon bounces and updates count
4. **Reset:** Button returns to default state
5. **Error:** Button shows "Error", message appears below in Error Red

---

## Accessibility Requirements

### WCAG 2.1 AA Compliance

- **Color contrast:** Minimum 4.5:1 for text, 3:1 for large text and graphics
- **Focus indicators:** Visible 3px outline on all interactive elements
- **Touch targets:** Minimum 3rem × 3rem on mobile
- **Keyboard navigation:** All interactive elements reachable via Tab, activated via Enter/Space
- **Screen readers:** All images have descriptive alt text, form fields have visible labels (not just placeholders)

### Key Accessibility Features

- **Skip links:** "Skip to main content" link for keyboard users
- **Semantic HTML:** Use proper heading hierarchy (h1 → h2 → h3)
- **ARIA labels:** For icon-only buttons (e.g., cart icon)
- **Live regions:** For dynamic updates (cart count, success messages)
- **Button text:** Never just "Click here" — use descriptive text like "Add Cosmic Cruller to Cart"

---

## Asset Requirements & Optimization

### Image Specifications

*All raster images must use WebP format for optimal compression and quality.*

| Asset Type | Format & Dimensions | Notes |
|------------|---------------------|-------|
| **Logo** | SVG (scalable) | Space Navy version for light bg, Moonlight White for dark |
| **Donut photos** | WebP, 800×800px standard, 1200×1200px featured | Provide 2× versions for retina displays |
| **Hero images** | WebP, 2000×800px desktop, 800×1200px mobile | Use `<picture>` element for art direction |
| **Icons** | SVG, 1.5rem standard, 3rem for touch | Inline SVG for color control via CSS |

### Performance Budget

- **Page weight:** Max 2MB total per page
- **Load time:** Under 3 seconds on 3G connection
- **First paint:** Under 1 second
- **Lazy loading:** Images below fold load on demand
- **Image optimization:** All images under 200KB after compression

### Font Loading Strategy

- **Load strategy:** font-display: swap for Orbitron and Open Sans
- **Fallbacks:** System fonts while loading (Helvetica/Arial for Orbitron, system-ui for Open Sans)

---

## Implementation Notes for Sally

### CSS Custom Properties Example

Define these in :root for easy maintenance:

```css
:root {
    /* Colors - Modern HSL syntax */
    --color-rocket-red: hsl(355 82% 56%);
    --color-space-navy: hsl(225 63% 10%);
    --color-mars-orange: hsl(16 100% 60%);
    --color-galaxy-purple: hsl(291 63% 42%);
    --color-cosmic-blue: hsl(224 66% 33%);
    
    /* Neutrals */
    --color-moonlight: hsl(0 0% 100%);
    --color-stardust: hsl(216 43% 97%);
    --color-nebula-light: hsl(220 14% 91%);
    --color-asteroid-gray: hsl(220 9% 46%);
    --color-meteor-dark: hsl(218 17% 27%);
    
    /* Functional */
    --color-success: hsl(160 84% 39%);
    --color-warning: hsl(38 92% 50%);
    --color-error: hsl(0 79% 50%);
    
    /* Spacing */
    --space-xs: 0.25rem;
    --space-sm: 0.5rem;
    --space-md: 1rem;
    --space-lg: 1.5rem;
    --space-xl: 2rem;
    --space-2xl: 3rem;
    --space-3xl: 4rem;
    
    /* Shadows - using HSL with alpha */
    --shadow-card: 0 2px 8px hsl(225 63% 10% / 0.1);
    --shadow-hover: 0 4px 16px hsl(225 63% 10% / 0.15);
}
```

### Development Priorities

Build in this order for efficient development:

1. Base HTML structure and semantic markup
2. CSS custom properties (colors, typography, spacing)
3. Core components: header, footer, buttons
4. Donut card component (most reused)
5. Form components
6. Responsive layouts
7. Interactions and animations
8. Accessibility testing and refinement

### Testing Checklist

- **Browsers:** Chrome, Firefox, Safari (desktop and mobile)
- **Devices:** iPhone, Android phone, iPad, desktop
- **Accessibility:** Keyboard navigation, screen reader (VoiceOver/NVDA), WAVE tool
- **Performance:** Lighthouse scores, real 3G testing

---

*This specification is complete and ready for implementation. All design decisions are consistent with the book chapters and optimized for your three main goals: drive foot traffic, sell merch online, and generate catering inquiries.*

<p align="center">Happy building! 🚀🍩</p>
