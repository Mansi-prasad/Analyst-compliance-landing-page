# Research Analyst Compliance Landing Page

A responsive, pixel-accurate landing page built with **pure HTML5 and CSS3**, converted directly from a Figma design (`FIGMA.fig`) for desktop (`1440px`), tablet (`768px`), and mobile (`375px`) viewports.

** LINK: https://analyst-compliance-landing-page.netlify.app/

## Features

- **Responsive Breakpoints**:
  - **Desktop (`> 1024px`, reference `1440px`)**: Two-column hero layout, horizontal navigation bar, and two-column *Why Compliance Matters* feature layout.
  - **Tablet (`<= 1024px`, reference `768px`)**: Centered hero layout, header CTA + slide-out menu trigger, and stacked feature cards.
  - **Mobile (`<= 576px`, reference `375px`)**: Compact `54px` sticky-style header, full-width stacked CTA buttons, and mobile-optimized typography and spacing.
- **Pure-CSS Interactive States**:
  - Primary and outline button hover inversions (`#4356d6`).
  - Feature card hover elevation (`#051aa3` border/heading + subtle drop shadow).
  - Slide-out drawer with dark backdrop overlay (`rgba(0, 0, 0, 0.7)`), close via `×` button or backdrop click, and body scroll lock while open.

## Project Structure

```text
.
├── index.html          # Semantic HTML structure & pure-CSS drawer markup
├── css/
│   └── style.css       # Design tokens, responsive layouts, hover states, drawer CSS
├── assets/             # Exported icons, illustrations, logo, and decorative vectors
└── README.md
```

## Design Tokens

- **Font Family**: `Roboto` (`400`, `500`, `600`, `700`, `800`) via Google Fonts
- **Primary Blue**: `#4356d6`
- **Primary Hover / Accent**: `#051aa3`
- **Surface / Card Background**: `#fafbff`
- **Card Border**: `#e2e7ff`
- **Nav Default Text**: `#282828`

## Getting Started

No build step or dependencies required.

1. Clone or download the repository.
2. Open `index.html` directly in any modern browser

```
