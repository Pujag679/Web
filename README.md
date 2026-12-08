# Personal Portfolio Website

A personal portfolio website for **Pujag Dallakoti**, a web developer. It presents a profile, skills, and sample projects in a single, simple page built with pure HTML and CSS (no frameworks or JavaScript).

## Purpose

This project serves as an online resume/portfolio. Visitors can learn who I am, see the technologies I work with, browse example projects, and find my contact details.

## Page Sections

- **Home (Hero)** – Displays the name, role ("Web Developer"), a short welcome message, a "Contact Me" button, and a profile photo.
- **About Me** – A short biography describing my background and goals in web development.
- **My Skills** – A grid of four cards: HTML5, CSS3, JavaScript, and Python.
- **My Projects** – A grid of three example projects: Portfolio Website, To-Do List, and Library System.
- **Contact Me** – Email and phone details.
- **Footer** – Copyright information.

## How It Works

- **Navigation** – Nav links use anchor links (`#home`, `#about`, etc.) that jump to each section, animated with `scroll-behavior: smooth`.
- **Sticky Header** – The navbar stays fixed at the top while scrolling using `position: sticky`.
- **Layout** – The hero uses Flexbox (text beside the photo); skills and projects use CSS Grid for even columns.
- **Hover Effects** – Skill and project cards lift slightly on hover via a `transform` transition.
- **Styling** – A blue theme (`#2563eb` accent, `#172554` dark header/footer) with a light background.

## Technologies Used

- **HTML5** – Semantic page structure (`header`, `main`, `section`, `article`, `footer`)
- **CSS3** – Flexbox, Grid, transitions, and sticky positioning

## Project Structure

```
Web/
├── index.html   # Page content and structure
└── style.css    # All styling and layout
```

## Getting Started

1. Clone or download this repository.
2. Open `index.html` in any modern web browser.
3. No installation, build step, or server required.

## Notes

- The profile photo is currently a placeholder image and can be replaced by editing the `img` `src` in `index.html`.
- The layout is designed for desktop screens.

## Contact

- **Email:** pujag@gmail.com
- **Phone:** +977-9800000000
