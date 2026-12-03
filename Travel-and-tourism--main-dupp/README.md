# Wanderlex / Destiny Travel Website

A responsive, multi-page travel and tourism website for discovering destinations, exploring curated travel packages, learning about the brand, and submitting a travel enquiry.

The project uses plain HTML and CSS, with no build tools or backend dependencies.

## Pages

- **Home** - introduces Wanderlex and highlights the travel experience.
- **Destinations** - showcases travel places including Bali, Switzerland, Maldives, Thailand, Kashmir, and the Himalayas.
- **Packages** - lists curated travel packages with duration, location, and price.
- **About** - describes the brand, vision, mission, and travel philosophy.
- **Contact** - provides example contact details and an enquiry form.

## Features

- Shared navigation across every page
- Responsive layouts for desktop and mobile screens
- Destination and travel package cards
- About, mission, and footer sections
- Image-based hero, banner, and card designs
- Contact form interface with required name and email fields
- External Cloudinary and Unsplash imagery

## Technologies

- HTML5
- CSS3
- Google Fonts loaded through CSS
- External image resources

## Project Structure

```text
.
|-- home.html
|-- home.css
|-- destination.html
|-- destination.css
|-- packages.html
|-- packages.css
|-- about.html
|-- about.css
|-- contact.html
|-- contact.css
`-- README.md
```

## Getting Started

No installation is required.

### Open directly

Open `home.html` in a web browser.

### Run with a local server

From the project folder, start any local static server. For example, with Python:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000/home.html
```

## Navigation

Each page can be reached from the navigation bar:

- [Home](home.html)
- [Destinations](destination.html)
- [Packages](packages.html)
- [About](about.html)
- [Contact](contact.html)

## Contact Form

The contact page currently provides a frontend form only. Its `action="#"` target does not send data to a server or store submissions. Connecting the form to an email service or backend API is required for a working enquiry system.

## Customization

- Update page content in the matching `.html` file.
- Update styles in the corresponding `.css` file.
- Replace external image URLs in the HTML to change photos.
- Update the navigation links consistently on every page.
- Replace the example email, phone number, and location in `contact.html`.

## Notes

- An internet connection is needed to load the external fonts, logo, and Unsplash or Cloudinary images.
- Package prices and contact information are sample content.
- The page currently uses both **Wanderlex** and **Destiny** branding.