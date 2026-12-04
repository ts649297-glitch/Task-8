# Responsive Laundry Services Landing Page

A responsive landing page for a laundry service built with semantic HTML5 and pure CSS3. The project features a flexible hero section and a pure-CSS mobile slide-out navigation drawer powered by the `:focus` pseudo-class—requiring zero JavaScript.

## Features

* **Responsive Flexbox Layout:** Uses CSS Flexbox for the header navigation bar and two-column hero section, automatically stacking vertically on screens `<= 768px`.
* **Pure-CSS Mobile Navigation Drawer:** On mobile and tablet viewports (`<= 768px`), the desktop navigation links are replaced by a hamburger button (`☰`). Clicking or focusing the button reveals a full-height slide-out drawer (`.menu-panel`) using adjacent sibling selectors (`.menu-btn:focus + .menu-panel`).
* **Responsive Media & Typography:** Fluid image scaling (`max-width: 450px; width: 100%;`) and adaptive text alignment ensure readability across desktop and mobile screens.

## Project Structure

```text
├── index.html      # Semantic HTML structure for header, mobile menu, and hero section
├── style.css       # Layout styling, Flexbox containers, media queries, and :focus menu logic
└── README.md       # Project documentation
