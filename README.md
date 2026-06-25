# Pricing Card Component

A responsive pricing/subscription card UI built with HTML and CSS.

## Preview

A three-section card displaying:
- A **join prompt** with a brief value description
- A **pricing section** highlighting the monthly subscription cost
- A **features list** of what's included in the plan

## Project Structure

```
├── index.html
└── style.css
```

## Setup

No dependencies or build tools required. Just open `index.html` in a browser.

> **Note:** The stylesheet is linked as `upperlink.css` in `index.html` but the file is named `style.css` — rename one to match the other.

## Tech

- HTML5
- CSS3 (Flexbox)

## Colors

| Role | Value |
|---|---|
| Primary teal | `hsl(179, 62%, 43%)` |
| Accent green | `hsl(71, 73%, 54%)` |
| Muted text | `hsl(218, 22%, 67%)` |
| Button green | `#b5d333` |
| Background | `#dce9f0` |

## Known Issues

- `font-family: [Karla]` in the CSS is invalid — should be `font-family: 'Karla', sans-serif`. Import the font from Google Fonts or use a fallback.
- Card width is hardcoded at `320px` inline — consider moving to CSS for easier maintenance.