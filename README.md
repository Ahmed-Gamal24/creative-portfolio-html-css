# Creative Portfolio — HTML & CSS

A creative-agency portfolio interface built with HTML and CSS. The site brings together a nine-item work gallery, service cards, article previews, a testimonial, and a separate contact page. Its main visual interaction combines image scaling with animated circular overlays on project cards.

![Desktop preview of the creative portfolio homepage](docs/preview.png)

## Highlights

- Dark hero section with outlined display typography.
- Three-column work gallery with CSS image transforms and circular hover overlays.
- Service cards using SVG illustrations.
- Article previews, a testimonial section, and a project inquiry call to action.
- Separate contact page sharing the main stylesheet.
- An additional layout experiment in `test.html` using Flexbox and media queries for service cards.

## Built with

| Technology | Purpose |
| --- | --- |
| HTML | Homepage sections, contact form, and layout demo |
| CSS | Typography, positioning, hover transitions, and the Flexbox experiment |
| WebP and SVG | Gallery images, article thumbnails, and service illustrations |

There are no JavaScript dependencies, package installs, or build tools.

## Run locally

```bash
git clone https://github.com/Ahmed-Gamal24/creative-portfolio-html-css.git
cd creative-portfolio-html-css
python3 -m http.server 8000 --bind 127.0.0.1
```

With Python 3 installed, open [localhost:8000](http://localhost:8000). Alternatively, open `index.html` directly in a browser.

| Page | Local address | Purpose |
| --- | --- | --- |
| Homepage | [localhost:8000](http://localhost:8000) | Portfolio gallery and agency sections |
| Contact | [localhost:8000/contact.html](http://localhost:8000/contact.html) | Contact form interface |
| Layout experiment | [localhost:8000/test.html](http://localhost:8000/test.html) | Service cards with Flexbox and breakpoint rules |

## Project structure

```text
.
├── index.html        # Portfolio homepage
├── contact.html      # Contact form layout
├── test.html         # Standalone service-card layout experiment
├── css/
│   └── style.css     # Shared styles and experimental breakpoint rules
├── imgs/             # WebP images and SVG illustrations
└── docs/
    └── preview.png   # Screenshot at a 1536 × 1000 desktop viewport
```

## Explore the interface

1. Open the homepage at a desktop viewport and hover over a gallery image.
2. Observe the image scale transition and the circular project overlay.
3. Follow **Contact** in the navigation to view the form layout.
4. Open `test.html` separately to inspect the service-card layout experiment.

## Current scope

This is an early static front-end project with sample agency content. The work-gallery destinations are demonstration links without project-detail pages, and the contact form has no backend delivery. The main pages use desktop-oriented positioning; the media queries belong to the standalone service-card experiment and do not provide full-site mobile support.

## Credits

Maintained by [Ahmed Gamal](https://github.com/Ahmed-Gamal24). Sample project names, testimonials, and service descriptions are presentation content rather than claims about professional client work. Third-party images and illustrations retain their respective owners' rights; no separate asset license is granted here.
