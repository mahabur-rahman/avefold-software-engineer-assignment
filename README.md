# AveFold Software Engineer Practical Assignment

A responsive personal profile card for the AveFold Software Engineer practical assignment. The complete application is contained in one HTML file and runs in a modern browser without installation or a development server.

## Features

- Displays Mahabur Rahman Annur's name, professional role, and three technical skills.
- Light and dark themes, with the selected theme saved in `localStorage` and the system preference used on first visit.
- Copy Email button with success feedback and a clear fallback message when clipboard access is unavailable.
- Responsive layout for desktop, tablet, and mobile screens.
- Semantic HTML, keyboard accessible controls, visible focus indicators, and reduced motion support.

## Personal profile

- **Name:** Mahabur Rahman Annur
- **Role:** Full-Stack Software Engineer
- **Skills:** TypeScript, React.js, Node.js
- **Email:** annur4395@gmail.com

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript

There is no backend, framework, package manager, or external dependency.

## Getting started

1. Clone the repository:

   ```sh
   git clone git@github.com:mahabur-rahman/avefold-software-engineer-assignment.git
   ```

   Or use the repository's HTTPS clone URL if SSH is not configured.
2. Open the cloned `avefold-software-engineer-assignment` folder.
3. Open `index.html` directly in a modern browser.

The theme toggle works when opened directly. Clipboard access depends on browser security and permissions; if it is unavailable, the page displays instructions to copy the visible email manually.

## Project structure

```text
avefold-software-engineer-assignment/
├── index.html
├── README.md
└── .gitignore
```

Created for the AveFold Software Engineer recruitment assignment.
