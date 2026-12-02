<div align="center">

# Personal Profile Card — Jogonnath Das Talukder

**A responsive, zero-JavaScript personal profile card built exclusively with semantic HTML5 and modern CSS3.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-0d9488?style=for-the-badge&logo=githubpages&logoColor=white)](https://jogonnath1.github.io/jogonnath-profile-card/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Pure CSS](https://img.shields.io/badge/JavaScript-0%25_Pure_CSS-0f766e?style=for-the-badge)](style.css)
[![License: MIT](https://img.shields.io/badge/License-MIT-d97706?style=for-the-badge)](LICENSE)

[View Live Site](https://jogonnath1.github.io/jogonnath-profile-card/) · [Report an Issue](https://github.com/jogonnath1/jogonnath-profile-card/issues) · [Contact](#contact)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Academic Submission Details](#academic-submission-details)
- [Key Features](#key-features)
- [CSS Architecture & Requirements Demonstrated](#css-architecture--requirements-demonstrated)
- [Responsive Breakpoints](#responsive-breakpoints)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Deployment (GitHub Pages)](#deployment-github-pages)
- [Customization](#customization)
- [Contact](#contact)
- [License](#license)

---

## Overview

This repository contains a modern, responsive **Personal Profile Card** designed and developed for **Jogonnath Das Talukder** using **100% pure HTML5 and CSS3**—with zero JavaScript, zero CSS frameworks, and zero external icon libraries (all UI icons are crisp, accessible inline SVGs).

It showcases a two-column editorial card layout featuring an interactive **Pearl / Midnight** theme toggle powered entirely by CSS `:checked` state selectors, custom properties, CSS Grid, Flexbox, and print-ready stylesheets.

---

## Academic Submission Details

| Field | Details |
| :--- | :--- |
| **Student Name** | Jogonnath Das Talukder |
| **Program** | B.Sc. in Computer Science & Engineering (CSE) — 4th Year (Exp. Spring 2027) |
| **Institution** | Leading University, Sylhet, Bangladesh |
| **Submitted To** | **Nargish Jahan**, Adjunct Lecturer |
| **Assignment** | Creative & Professional Personal Profile Card (HTML & CSS) |

---

## Key Features

- **Pure-CSS Theme Switcher (`Pearl Mode` / `Midnight`):** Interactive light/dark toggle built solely with an accessible hidden checkbox (`role="switch"`), `:checked` combinators, `body:has(.theme-checkbox:checked)`, and CSS custom properties.
- **Identity Sidebar & Framed Portrait:** Circular portrait (`images/profile.jpg`) inside a multi-stop gradient ring (`.photo-ring`) with hover scale transitions, role tagline, location badge, languages bar, recognition tags, and key CV metrics (`26+` Tech Certs, `3×` IEEE Best Ambassador, `5.00` HSC & SSC GPA).
- **Short Introduction & Core Skills:** Concise professional bio paired with a wrapped list of technical skill chips (Python, C/C++, Java, SQL, Generative & Agentic AI, Hadoop & Spark, System Design, DevOps & Cyber Security, Research & Data Analysis).
- **Educational Information Timeline:** Vertical CSS timeline detailing B.Sc. in CSE (Leading University), HSC Science (Border Guard Public School & College, GPA `5.00 / 5.00`), and SSC Science (The Aided High School, GPA `5.00 / 5.00`).
- **Clickable Contact & Portfolio Grid:** Direct interactive tiles for Email, Phone, LinkedIn, GitHub, and Verified Certificates Portfolio with custom inline SVG icons.
- **Accessibility, Motion & Print Support:** Includes semantic landmarks (`<header>`, `<main>`, `<article>`, `<section>`, `<footer>`), `:focus-visible` keyboard focus rings, `@media (prefers-reduced-motion: reduce)` fallbacks, and clean `@media print` styling.

---

## CSS Architecture & Requirements Demonstrated

| CSS Concept | Implementation in [`style.css`](style.css) |
| :--- | :--- |
| **Colors & Theming** | `:root` light palette (`Pearl Mode`) and `.theme-checkbox:checked + .page-canvas` dark palette (`Midnight`) using semantic CSS variables (`--page-bg`, `--card-bg`, `--accent-primary`, `--accent-gold`, etc.) |
| **Backgrounds & Effects** | Multi-stop `linear-gradient` canvas and sidebar, ambient blurred `radial-gradient` orbs (`.orb-one`, `.orb-two`), subtle sidebar dot-grid (`::before`), and frosted `backdrop-filter: blur(...)` utility bars |
| **Borders & Dividers** | Gradient avatar ring, hairline card borders, `border-left` intro accent bar, vertical timeline rail, pill borders, and topbar/footer dividers |
| **Spacing (`margin` & `padding`)** | Consistent spacing rhythm across `.page-canvas`, `.card-wrapper`, `.profile-sidebar`, `.profile-main`, `.edu-card`, `.skill-chip`, and `.contact-tile` |
| **Sizing (`width` & `height`)** | Fluid container (`width: 100%; max-width: 980px; min-height: 620px`), `325px minmax(0, 1fr)` desktop grid track, and `164px × 164px` circular avatar frame |
| **Text Alignment** | `text-align: center` on sidebar identity & metric tiles, `text-align: justify` on `.intro-text` (switching to `left` on mobile), `text-align: left` on main content sections, and `text-align: right` on `.edu-badge` |

---

## Responsive Breakpoints

| Breakpoint | Layout Behavior |
| :--- | :--- |
| **Desktop (`> 820px`)** | Two-column CSS Grid (`325px` sidebar + fluid main panel) inside a `980px` max-width wrapper |
| **Tablet (`≤ 820px`)** | Collapses `.profile-card` to a single-column stack with horizontal divider between sidebar and main content |
| **Footer Stack (`≤ 640px`)** | Centers and wraps `.assignment-footer` metadata cleanly |
| **Mobile (`≤ 560px`)** | Stacks `.card-topbar`, switches `.contact-grid` to 1 column, enables wrapped wide contact text, and aligns `.intro-text` to `left` |

---

## Project Structure

```text
jogonnath-profile-card/
├── index.html          # Semantic HTML5 markup for the profile card
├── style.css           # Pure CSS3 layout, design tokens, theme toggle & media queries
├── images/
│   └── profile.jpg     # Portrait photograph (154×154 rendered inside 164×164 ring)
├── README.md           # Project documentation
├── LICENSE             # MIT License
└── .gitignore          # Ignore rules for OS, editor, and log files
```

---

## Getting Started

### Prerequisites

No build tools, package managers, or runtime dependencies are required—only a modern web browser (Chrome, Edge, Firefox, or Safari).

### Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/jogonnath1/jogonnath-profile-card.git
   cd jogonnath-profile-card
   ```
2. **Open in your browser:**
   - Double-click `index.html`, **or**
   - Serve locally with Python or VS Code Live Server:
     ```bash
     python -m http.server 8080
     ```
     Then visit `http://localhost:8080`.
3. Use the **Pearl Mode / Midnight** toggle in the top-right bar to switch themes.

---

## Deployment (GitHub Pages)

This project is a static site and deploys directly from the `main` branch root:

1. Push the repository to GitHub on the `main` branch.
2. Open **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
4. Access the published page at:
   `https://jogonnath1.github.io/jogonnath-profile-card/`

---

## Customization

To adapt this template for your own profile:

1. Replace `images/profile.jpg` with your own square portrait photo.
2. Update personal identity, bio, skills, timeline entries, and contact links in [`index.html`](index.html).
3. Adjust color tokens under `:root` (Pearl Mode) and `.theme-checkbox:checked + .page-canvas` (Midnight Mode) in [`style.css`](style.css).

---

## Contact

- **Email:** [Jogonnath001@gmail.com](mailto:Jogonnath001@gmail.com)
- **Phone:** [+880 1891-498745](tel:+8801891498745)
- **LinkedIn:** [linkedin.com/in/jogonnath-das-talukder](https://www.linkedin.com/in/jogonnath-das-talukder-8274b52b1?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app)
- **GitHub:** [github.com/jogonnath1](https://github.com/jogonnath1)
- **Certificates Portfolio:** [Verified Credentials Drive](https://drive.google.com/drive/folders/1Ov4s-PswKnuDztRWBAIOyZtxZJogr35f?usp=sharing)

---

## License

This project is open source and available under the [MIT License](LICENSE).
