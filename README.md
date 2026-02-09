# A3 — Responsive Layout & Readability Pass

## 1) Design goals
The goal of this update was to make the page readable, predictable, responsive and accessible across screen sizes by constraining line length, using consistent spacing and width, and ensuring keyboard and screen-reader usability.

## 2) Three biggest layout changes
1. Constrained the content width using centered layout containers and a `max-width` on the article to avoid edge to edge text.
2. Replaced default browser margins with a consistent spacing system using `article > * + *` for predictable vertical rhythm.
3. Make the teaser card layout responsive accross screen sizes


## 3) Responsive behavior
- The navigation uses flex wrapping so links stack cleanly on small screens.
- The teaser cards stack in a single column on mobile and switch to two columns at a larger breakpoint.

## 4) Before / After screenshots
- **Before (mobile width):** `screenshots/before-mobile.png`
- **After (mobile width):** `screenshots/after-mobile.png`

## 5) DevTools insight
Using Chrome DevTools (Computed -> Box Model), I observed that default heading and list margins caused inconsistent spacing. I reset those margins and applied a single spacing rule (`article > * + *`) to control layout rhythm intentionally.
