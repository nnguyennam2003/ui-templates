# UI Templates

A collection of landing pages and layouts that I coded **by hand** from Figma designs, using plain **HTML, CSS and JavaScript**. Every line of markup, styling and interaction in this repo was written by me, without AI code generation, to show what I can build with the fundamentals.

## What this repo shows

- Turning a Figma design into clean, semantic HTML and well-organised CSS (BEM-style class names, a reset file, separate layout/component styles)
- Matching fonts, colours, spacing and sizes to the design
- Responsive layouts with media queries (templates 2-5)
- Vanilla JavaScript for interactions, such as the mobile sidebar menu and dynamically rendered repeated sections
- Light use of libraries where they make sense (Swiper for carousels, Boxicons for icons, TailwindCSS in one template)

## Templates

| Template | Stack | Highlights |
| --- | --- | --- |
| [tourm-travel-agency](./tourm-travel-agency) | HTML, TailwindCSS, JS, SwiperJS, Boxicons | Travel agency landing page, pixel-perfect at 1920px. Sections are rendered from a JS data file, with Swiper carousels and hover states |
| [web-agency-showcase](./web-agency-showcase) | HTML, SCSS, JS, SwiperJS, Boxicons | Web agency landing page. Styles are split into base, layout, components and themes with SCSS |
| [creative-studio](./creative-studio) | HTML, CSS, JS | Studio website with concepts, innovation and news sections. Responsive, with a slide-in mobile menu |
| [resto-restaurant](./resto-restaurant) | HTML, CSS, JS | Restaurant landing page with a custom heading font and a responsive layout |
| [hiking-adventure](./hiking-adventure) | HTML, CSS | Hiking and outdoor promo page with a hero banner, menu and discount sections |

## Run a template

Each template is self-contained. Open its `index.html` in a browser, or serve the folder with any static server (for example the VS Code Live Server extension).

## Notes

- Some templates load Swiper and Boxicons from a CDN, so they need an internet connection.
- The tourm-travel-agency template is desktop-only (1920px). I focused on pixel accuracy there and did not build the responsive version.
