# 🌐 SEVEN — Software & Digital Studio | Personal Portfolio

A personal developer portfolio website built for **Robson Andrade** and **SEVEN — Software & Digital Studio**, designed with an editorial layout, a global carbon-fiber wallpaper, and a custom **Bronze Fumê Satinado** (satin smoked bronze) glassmorphism aesthetic.

> **Personal Portfolio Notice:** This is an original static portfolio website created to showcase software engineering work, academic background, certifications, and direct contact channels.

---

## 📋 Overview

This website presents a dark, high-contrast editorial interface tailored for software engineering and digital product development:

* **Visual Identity:** Deep smoked-bronze surfaces with a subtle satin sheen (*Bronze Fumê Satinado*), fine bronze borders, and a repeating diagonal carbon-fiber backdrop.
* **Navigation & Page Sections:**
  * **Header:** Brand monogram/logo (*SEVEN — Software & Digital Studio*), section navigation links, resume action, and responsive mobile drawer.
  * **Hero & Technical Dossier:** Positioning statement, availability badge, key metrics, stack overview, and direct social/platform links.
  * **Professional Profile:** Personal introduction, software engineering approach, core pillars (*Frontend Architecture*, *Systems & Cloud*, *AI & Automation*), and portrait integration.
  * **Selected Portfolio:** Interactive project grid with dual-state visual support (static card preview and detailed modal view upon click).
  * **Education & Certifications:** Academic progression (Analysis and Systems Development at Estácio de Sá), frontend specialization, AI bootcamp, and QA training.
  * **Contact & Floating Action:** Direct contact cards, one-click email copy with toast feedback, and a fixed floating WhatsApp button.

---

## 🛠️ Tech Stack

* **HTML5:** Semantic structure across fixed header, hero, profile, portfolio, education, contact, and floating action sections.
* **Tailwind CSS (via CDN):** Utility-first styling for responsive grids, spacing, fixed positioning, and media sizing without a build pipeline.
* **Custom CSS3 (`<style>`):** Custom rules for the *Bronze Fumê Satinado* glass finish (`backdrop-filter`, translucent gradients, subtle borders, satin sheen) and diagonal carbon-fiber backdrop.
* **Vanilla JavaScript (Embedded):** Dynamic portfolio card rendering from `projectsData` and interactive modal controls (open/close and image/content switching).
* **Google Fonts:** Editorial typography pairing *Cormorant Garamond* (headings/highlights) with *Plus Jakarta Sans* (body copy and UI elements).
* **Font Awesome:** Vector icon library for social links, skill highlights, and the floating WhatsApp button.

---

## 🏗️ Architectural Decisions & Trade-Offs

* **Static Website, Not a Bundled Application:** This project is delivered as a lightweight, self-contained portfolio website rather than a multi-route SPA or mobile app.
* **Tailwind CSS via CDN & No `package.json`:** Because the site relies on a single self-contained `index.html` with Tailwind CSS loaded via CDN and embedded JavaScript, there is **no `package.json`**, **no `node_modules` dependency tree**, and **no build or compilation step**—it runs directly in any modern browser and deploys immediately to static hosts.
* **Trade-Offs:** While a zero-build setup maximizes portability and instant inspection, loading Tailwind via CDN and keeping scripts inline is intentionally scoped for a single-page portfolio rather than a large application requiring tree-shaking or modular state bundling.

---

## ✨ Key Features & Technical Solutions

* **Smoked Satin Bronze Finish:** Low-transparency bronze-tinted glass panels with subtle specular highlights layered over a carbon-fiber backdrop without sacrificing text contrast.
* **Dual-State Media Integration:** Independent preview images for both the static project cards and the expanded technical modal views, alongside custom header branding and profile framing.
* **Interactive Project Modals:** Clicking any project card opens a technical breakdown displaying summary, challenge/architecture notes, tech tags, and repository links.
* **Zero-Friction User Utilities:** One-click clipboard email copy with non-intrusive toast notifications and a fixed bottom-right WhatsApp shortcut styled to match the surrounding bronze glass surfaces.

---

## 📁 Repository Structure

```text
portfolio/
├── index.html          # Self-contained HTML, custom CSS, Tailwind CDN & embedded JS
├── README.md           # Project documentation and architectural overview
└── assets/
    └── img/
        ├── seven.png   # Studio monogram/logo
        ├── robson.jpg  # Profile portrait
        └── ...         # Project card and modal screenshots
```

---

## 🚀 Running Locally & Deploying

No `npm install` or build commands are required:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/RobsonAndrade1/PORTFOLIO-REPO-NAME.git](https://github.com/RobsonAndrade1/PORTFOLIO-REPO-NAME.git)
   cd PORTFOLIO-REPO-NAME
   ```
2. **Verify asset paths:** Ensure all referenced image paths inside `index.html` (such as `./assets/img/seven.png`, `./assets/img/robson.jpg`, and project screenshots) match exact filenames and extensions (case-sensitive on Linux/GitHub Pages).
3. **Preview locally:** Open `index.html` directly in any modern browser or serve the folder using a local static server (e.g., VS Code Live Server).
4. **Deploy:** Push the files to GitHub and publish via **GitHub Pages** or **Vercel** with zero build configuration.

---

## 👤 Author

**Robson Andrade** — Full-Stack Developer & AI Builder  
