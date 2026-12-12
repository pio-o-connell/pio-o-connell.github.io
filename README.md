# Pio O'Connell – CV & Portfolio
A responsive personal website that presents my professional experience, education, technical skills, selected projects and contact details.
**Live site:** [https://pio-o-connell.github.io/](https://pio-o-connell.github.io/)

## Overview
Static single-page fully responsive CV / portfolio site built with semantic HTML, Bootstrap 3 and custom CSS/JS for both desktop and mobile.

The portfolio itself is a static GitHub Pages website. The three software applications it showcases (Deferment, Blogger-2026 and Airline2026) are separate projects, each with its own GitHub repository and its own Heroku deployment; none of them is hosted by this site.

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
- Portfolio / project showcase with Image carousels
- Semantic HTML & accessible navigation
- Google analytics

## Software Applications
The Portfolio section opens with six software applications, shown as project cards with a live application link and a GitHub source link. The three newest are described below; Harmonia, GeoCompare and Returning Racer are listed under [Full Project Details](#full-project-details).

| Project | Description | Technologies | Deployment |
| :--- | :--- | :--- | :--- |
| **Deferment** | Student deferral management system supporting student applications and lecturer and administrator workflows. Layered Java MVC with controllers, services, repositories and XML-based Spring configuration. | Java 25, Spring MVC, Spring Security, Spring JDBC, Spring transaction management, Maven, JSP/JSTL, Apache Tiles, PostgreSQL (Neon) | Heroku with Neon PostgreSQL |
| **Blogger-2026** | Restoration and extension of an original 2014 blogging application: blog browsing, user authentication, creating and managing posts, and comments. Server-rendered PHP with PDO database access. | PHP, Composer, PDO, MySQL, PostgreSQL (Neon), JavaScript, Playwright | Heroku with Neon PostgreSQL |
| **Airline2026** | Restoration and extension of an original 2014 airline booking student project: flight search and selection, session-based cart, aircraft-specific seat selection, passenger details and booking workflow. Server-rendered PHP with a database-driven MVC-style structure. | PHP, PDO, MySQL, PostgreSQL (Neon), JavaScript, Playwright, Stripe (test mode) | Heroku with Neon PostgreSQL |

### Live applications
- Deferment: [https://deferment-system-1abc2c57b9e7.herokuapp.com/](https://deferment-system-1abc2c57b9e7.herokuapp.com/)
- Blogger-2026: [https://blogger-2026-0d77920d1487.herokuapp.com/](https://blogger-2026-0d77920d1487.herokuapp.com/)
- Airline2026: [https://airline2026-0fa3e629ff1f.herokuapp.com/](https://airline2026-0fa3e629ff1f.herokuapp.com/)

### Source code
- Deferment: [github.com/pio-o-connell/Deferment](https://github.com/pio-o-connell/Deferment)
- Blogger-2026: [github.com/pio-o-connell/Blogger-2026](https://github.com/pio-o-connell/Blogger-2026)
- Airline2026: [github.com/pio-o-connell/Airline2026](https://github.com/pio-o-connell/Airline2026)

### Notes
- Deployed does not mean production-ready. Each project's own README describes what has and has not been verified.
- Airline2026 is an educational demonstration. It uses Stripe in test mode only and is not a production airline booking or payment service.

## Full Project Details
The earlier projects are also listed as cards in Software Applications. Their full write-ups, screenshots and technical details are in the Full Project Details section of the site.

| Project            | Description                                                              | Tech / Type                   | Deployment         |
|--------------------|--------------------------------------------------------------------------|-------------------------------|--------------------|
| **Harmonia**       | Full-stack gardening services and blog application (Code Institute)      | Python / Django               | Heroku             |
| **GeoCompare**     | Country population, currency and language quiz (Code Institute)          | JavaScript, REST Countries API| GitHub Pages       |
| **Returning Racer**| Static bicycle catalogue with contact form                               | HTML / CSS                    | GitHub Pages       |

- Harmonia: [live](https://harmonia2-26315d699cf1.herokuapp.com/) | [source](https://github.com/pio-o-connell/Harmonia)
- GeoCompare: [live](https://pio-o-connell.github.io/JS-hackathon-poio-4/) | [source](https://github.com/pio-o-connell/JS-hackathon-poio-4-mvc)
- Returning Racer: [live](https://returningracer.github.io/) | [source](https://github.com/ReturningRacer/returningracer.github.io)

## Responsive Design
The website uses Bootstrap 3 responsive breakpoints (`xs`, `sm`, `md`, `lg`) to deliver optimised layouts for both desktop and mobile devices. The Software Applications cards sit in three columns from the `sm` breakpoint upwards and stack vertically on mobile.

## Project Structure

```
/
├── index.html
├── menu.css
├── bootstrap.css
├── bootstrap.js
├── jquery-1.11.3.min.js
├── Images/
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