# Pio O'Connell – CV & Portfolio
A responsive personal website that presents my professional experience, education, technical skills, selected projects and contact details.
**Live site:** [https://pio-o-connell.github.io/](https://pio-o-connell.github.io/)

## Overview
Static single-page fully responsive CV / portfolio site built with semantic HTML, Bootstrap 3 and custom CSS/JS for both desktop and mobile.

The portfolio itself is a static GitHub Pages website. The six software applications it showcases are separate projects, each with its own GitHub repository and its own live deployment; none of them is hosted by this site.

## Site Navigation
The Portfolio menu has two sections:

```
Portfolio
├── Software Applications
│   ├── Deferment
│   ├── Blogger-2026
│   ├── Airline2026
│   ├── Harmonia
│   ├── GeoCompare
│   └── Returning Racer
└── Graphic Design
    ├── Artwork
    │   ├── Magazine Covers
    │   ├── Logos and Branding
    │   └── Interactive Graphics
    └── Website Design
        ├── Harmonia
        ├── GeoCompare
        ├── Returning Racer
        ├── Deferment
        ├── Blogger-2026
        └── Airline2026
```

- **Software Applications** contains six project cards. Each card has the project's icon, a summary, its technologies, a live application link and a GitHub source link.
- **Graphic Design** contains Artwork and Website Design. On desktop and tablet, each Website Design link opens the matching image in the carousel; on mobile it jumps to that project’s expandable screenshot section. The Website Design submenu includes Harmonia, GeoCompare, Returning Racer, Deferment, Blogger-2026 and Airline2026.
- **Full Project Details** is a separate top-level menu item. It contains a detailed write-up of all six projects, each with an expandable Technical Details section.

## Technologies
- HTML5
- CSS3
- JavaScript
- Bootstrap 3
- Font Awesome
- Google Fonts
- Git / GitHub Pages

## Features
- Fully responsive layout (Bootstrap 3 grid)
- Mobile-friendly navigation
- Clear CV sections (Experience, Education, Skills, Portfolio, Full Project Details, Contact)
- Portfolio / project showcase with image carousels
- Expandable mobile screenshot sections for Website Design projects
- Semantic HTML & accessible navigation
- Google analytics

## Software Applications
Each of the six applications has a project card under Portfolio → Software Applications and a full write-up under Full Project Details. This README is an overview and index; the detailed technical explanations are on the website.

| Project | Description | Technologies | Deployment |
| :--- | :--- | :--- | :--- |
| **Deferment** | Student deferral management system supporting student applications and lecturer and administrator workflows. Layered Java MVC with controllers, services, repositories and XML-based Spring configuration. | Java 25, Spring MVC, Spring Security, Spring JDBC, Spring transaction management, Maven, JSP/JSTL, PostgreSQL (Neon) | Heroku with Neon PostgreSQL |
| **Blogger-2026** | Restoration and extension of an original 2014 blogging application: blog browsing, user authentication, creating and managing posts, and comments. Server-rendered PHP with PDO database access. | PHP, Composer, PDO, MySQL, PostgreSQL (Neon), JavaScript, Playwright | Heroku with Neon PostgreSQL |
| **Airline2026** | Restoration and extension of an original 2014 airline booking student project: flight search and selection, session-based cart, aircraft-specific seat selection, passenger details and booking workflow. Server-rendered PHP with a database-driven MVC-style structure. | PHP, PDO, MySQL, PostgreSQL (Neon), JavaScript, Playwright, Stripe (test mode) | Heroku with Neon PostgreSQL |
| **Harmonia** | Full-stack gardening services and blog application, built for the Code Institute Full Stack Software Developer Bootcamp. | Python, Django, HTML5, CSS3, JavaScript, Bootstrap 5 | Heroku |
| **GeoCompare** | Country population, currency and language quiz using the REST Countries API, built for the Code Institute bootcamp. | HTML5, CSS3, JavaScript, REST Countries API | GitHub Pages |
| **Returning Racer** | Static, image-driven bicycle catalogue with a contact form. | HTML5, CSS3 | GitHub Pages |

### Live applications
- Deferment: [https://deferment-system-1abc2c57b9e7.herokuapp.com/](https://deferment-system-1abc2c57b9e7.herokuapp.com/)
- Blogger-2026: [https://blogger-2026-0d77920d1487.herokuapp.com/](https://blogger-2026-0d77920d1487.herokuapp.com/)
- Airline2026: [https://airline2026-0fa3e629ff1f.herokuapp.com/](https://airline2026-0fa3e629ff1f.herokuapp.com/)
- Harmonia: [https://harmonia2-26315d699cf1.herokuapp.com/](https://harmonia2-26315d699cf1.herokuapp.com/)
- GeoCompare: [https://pio-o-connell.github.io/JS-hackathon-poio-4/](https://pio-o-connell.github.io/JS-hackathon-poio-4/)
- Returning Racer: [https://returningracer.github.io/](https://returningracer.github.io/)

### Source code
- Deferment: [github.com/pio-o-connell/Deferment](https://github.com/pio-o-connell/Deferment)
- Blogger-2026: [github.com/pio-o-connell/Blogger-2026](https://github.com/pio-o-connell/Blogger-2026)
- Airline2026: [github.com/pio-o-connell/Airline2026](https://github.com/pio-o-connell/Airline2026)
- Harmonia: [github.com/pio-o-connell/Harmonia](https://github.com/pio-o-connell/Harmonia)
- GeoCompare: [github.com/pio-o-connell/JS-hackathon-poio-4-mvc](https://github.com/pio-o-connell/JS-hackathon-poio-4-mvc)
- Returning Racer: [github.com/ReturningRacer/returningracer.github.io](https://github.com/ReturningRacer/returningracer.github.io)

### Notes
- Deployed does not mean production-ready. Each project's own README describes what has and has not been verified.
- Airline2026 is an educational demonstration. It uses Stripe in test mode only and is not a production airline booking or payment service.
- Project icons are each application's own favicon.

## Full Project Details
A separate section of the site with a detailed write-up of each of the six projects, in the same order as the Software Applications menu: description, purpose, highlights, expandable Technical Details with grouped technology badges, and live and GitHub links.

## Responsive Design
The website uses Bootstrap 3 responsive breakpoints (`xs`, `sm`, `md`, `lg`) to deliver optimised layouts for desktop, tablet and mobile devices. The Software Applications cards sit in three columns from the `sm` breakpoint upwards and stack vertically on mobile. Website Design screenshots appear in a carousel on tablet and desktop and in individually expandable project sections on mobile. The nested Portfolio menu opens as flyouts on desktop, expands downward on tablet widths where a sideways flyout would overflow, and becomes a tap-to-expand list on mobile.

## Project Structure

```
/
├── index.html
├── menu.css
├── bootstrap.css
├── bootstrap.js
├── jquery-1.11.3.min.js
├── Images/
│   ├── software-applications/   (favicons for Deferment, Blogger-2026, Airline2026)
│   └── previous-projects/       (website screenshots for all six projects)
└── README.md
```

## Deployment
The website is deployed using **GitHub Pages**.  
Live site: [https://pio-o-connell.github.io/](https://pio-o-connell.github.io/)  



## Author
**Pio O'Connell**  
- [CV Website](https://pio-o-connell.github.io/)
- [Source Code](https://github.com/pio-o-connell/pio-o-connell.github.io/)
- [GitHub](https://github.com/pio-o-connell)  
- [LinkedIn](http://www.linkedin.com/in/pio-o-connell-5a808711)  
- Email: pio-o-connell@hotmail.com