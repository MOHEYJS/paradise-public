# Paradise Events

## Project Overview

Paradise Events is a responsive, single-page marketing website for a premium event-planning and management company in Qatar. It presents the company, its services and client experience, and gives prospective customers a way to request an appointment.

The site provides a central place to explore the company's event services and start a conversation with its team. It is a static front end; it does not include a server application or data store.

## Screenshot

![Project Screenshot](1.webp)
![Project Screenshot](2.webp)
![Project Screenshot](3.webp)
![Project Screenshot](4.webp)
![Project Screenshot](5.webp)
![Project Screenshot](6.webp)
## Features

- Responsive navigation with a collapsible off-canvas menu on smaller screens.
- Company introduction and event photography.
- Five service descriptions: wedding planning, exhibitions and conferences, technical services and production, catering and hospitality, and flowers and decor.
- Reasons to choose the company and a list of selected client categories and names.
- Appointment form with required-field checks that opens a prefilled WhatsApp message.
- Newsletter email and consent validation with an on-page confirmation. The form does not submit to a mailing-list service.
- Contact information, in-page navigation, and social-platform links.
- Scroll-responsive navigation styling, a loading overlay, and AOS entrance animations.
- Page title, description, and social-sharing metadata.

## Technologies Used

### Frontend

- HTML5
- CSS3
- JavaScript
- Bootstrap 5.3.3 for responsive layout and interface components

### Backend

- None. The application is a static website.

### Database

- None.

### Frameworks & Libraries

- Bootstrap Icons 1.11.3 for icons.
- jQuery 3.7.1 for DOM events and form handling.
- AOS 2.3.1 (Animate On Scroll) for entrance animations.
- Alexandria and Bastliga One fonts, served from the local project assets.

### Tools & APIs

- WhatsApp click-to-chat URL (`wa.me`) for appointment requests.
- Public CDNs (jsDelivr, unpkg, and code.jquery.com) to load the frontend libraries.
- A static HTTP server for local development; no build tool or package installation is required.

## Project Structure

```text
.
├── App/
│   ├── index.html                 # The complete single-page website
│   ├── css/
│   │   └── style.css              # Custom styles and responsive adjustments
│   ├── fonts/                     # Locally served web fonts
│   ├── images/                    # Website photography, logo, and graphic assets
│   └── js/
│       ├── main.js                # Navigation effects and form behavior
│       └── aos-random-animations.js # Assigns entrance animations to eligible elements
├── data/                          # Additional design/source assets; not loaded by the site
├── documentation/
│   ├── README.md
│   └── screenshot.png
└── paradise events 2.pdf          # Additional project material
```

The website is served from `App/`; its HTML refers to that folder's `css/`, `js/`, `images/`, and `fonts/` assets. The files under the root `data/` directory are not referenced by the running page.

## How It Works

The browser loads `App/index.html`, which contains the page layout and content. Bootstrap, Bootstrap Icons, jQuery, and AOS are loaded from external CDNs; custom styles, scripts, images, and fonts are loaded from `App/`.

The page is arranged as a single scrollable landing page with in-page navigation to the company, services, differentiators, booking, and contact content. Bootstrap's responsive grid and off-canvas component adapt the layout and navigation to narrower screens. The custom JavaScript shrinks the navigation after scrolling, removes the loading overlay after page load (with a fallback timeout), and sets up AOS animations.

Submitting the appointment form validates the name, phone, event date, and consent checkbox in the browser, then navigates to WhatsApp with a prefilled message. Submitting the newsletter form checks the email format and consent, displays an on-page success message, and resets the form. It does not send the address to a mailing-list provider.

## Installation & Setup

### Prerequisites

- PHP 7.4 or newer, or Python 3, to serve the static files locally.
- An up-to-date web browser.
- An internet connection for the CDN-hosted libraries.

There are no project package manifests or dependency-install steps.

### Run locally

From the repository root, start either available static server:

```bash
# PHP
php -S 127.0.0.1:8000 -t App
```

Or:

```bash
# Python 3
python3 -m http.server 8000 --directory App
```

Then open <http://127.0.0.1:8000> in a browser. Stop the server with `Ctrl+C`.

No database setup, build step, or environment file is required.

## Configuration

The project does not define environment variables or read a `.env` file. The WhatsApp destination used by the appointment form is hard-coded in `App/js/main.js`. Contact details, navigation, and social links are in `App/index.html`. Update those values in the source if deploying a different business configuration; do not put private credentials in client-side code.

The website's Bootstrap, Bootstrap Icons, jQuery, and AOS assets are loaded from CDNs, so those resources need to be reachable by visitors.

## Main Features Explained

### Responsive company and services presentation

The landing page introduces Paradise Events and describes its planning, production, hospitality, and decor services. Responsive Bootstrap layout rules and custom CSS adapt the navigation, imagery, and content layout for different viewport widths.

### Appointment requests through WhatsApp

The appointment form requires a name, phone number, event date, and consent. On valid submission, the browser constructs an encoded message from those fields and opens it in WhatsApp. No appointment record is saved by this site.

### Newsletter form feedback

The newsletter form checks that an email address is present and well-formed and that consent is selected. It then displays a success alert and clears the form. This is front-end feedback only; there is no newsletter subscription integration.

### Motion and navigation

The header changes styling after scrolling. A page-loading overlay is removed after the page load event, with a timeout fallback, and AOS is used for entrance effects on page elements.

## Future Improvements

The following are suggestions, not existing capabilities:

- Connect appointment requests to a secure backend or a managed booking service.
- Integrate the newsletter form with a mailing-list provider and provide clear subscription status.
- Replace generic social-platform links with the company's official profile URLs.
- Move frequently changed company details into a maintainable content-management workflow.
- Add automated checks for broken links, accessibility, and responsive layouts.

## Author

The page metadata identifies **Paradise Events** as the site author. No individual author or maintainer is identified in the project files.
