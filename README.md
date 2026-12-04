# Personal Portfolio Website

An accessible, responsive, multi-page personal portfolio built with semantic HTML5 and a single shared CSS stylesheet, following WCAG 2.2 Level AA principles and technical SEO best practices.

## Project Structure

```text
personal-portfolio/
├── index.html          # Home page (introduction, role, profile image, CTAs)
├── about.html          # About page (bio, education, career objectives, quick facts)
├── skills.html         # Skills page (HTML5, CSS3, JavaScript, WCAG 2.2, SEO, tooling)
├── projects.html       # Projects page (semantic project cards with tech tags & links)
├── contact.html        # Contact page (contact info in <address> & accessible form)
├── css/
│   └── style.css       # Shared responsive stylesheet with WCAG-compliant contrast & focus
├── images/
│   ├── profile-placeholder.svg
│   ├── project-accessibility.svg
│   ├── project-editorial.svg
│   └── project-tasks.svg
└── README.md           # Project documentation
```

## Key Features

- **Semantic HTML5**: Uses `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, and `<address>` with one `<h1>` per page and logical heading hierarchy.
- **WCAG 2.2 Level AA Focus**:
  - Skip-to-main-content link on every page.
  - Clearly visible `:focus-visible` outlines (`3px solid`).
  - Color contrast >= 4.5:1 for text and >= 3:1 for form borders.
  - Minimum `44px` interactive target heights for navigation links, buttons, and form controls.
  - `aria-current="page"` on the active navigation link.
  - Native HTML5 form validation with explicit `<label>` elements and `aria-describedby` hints.
  - Respects `prefers-reduced-motion: reduce`.
- **SEO Metadata**: Unique `<title>`, `<meta name="description">`, `<meta name="author">`, UTF-8 charset, and responsive viewport on every page.

## How to Run Locally

Because this is a static HTML/CSS site, you can open `index.html` directly in a browser or serve it over a local HTTP server (recommended for testing and Lighthouse audits):

Using Node.js:

```bash
npx serve .
```

Then open the local URL printed in your terminal (for example, `http://localhost:3000`).
