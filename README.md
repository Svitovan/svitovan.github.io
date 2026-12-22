# Aleš Janáček — Personal Portfolio & CV

[![Live Demo](https://img.shields.io/badge/Live_Site-svitovan.github.io-a7192e?style=for-the-badge&logo=githubpages&logoColor=white)](https://svitovan.github.io)
[![Download CV](https://img.shields.io/badge/Download_CV-PDF-741122?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://svitovan.github.io/CV-Ales-Janacek.pdf)
[![CI](https://img.shields.io/github/actions/workflow/status/Svitovan/svitovan.github.io/ci.yml?branch=master&style=for-the-badge&label=CI&logo=githubactions&logoColor=white)](https://github.com/Svitovan/svitovan.github.io/actions)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aleš_Janáček-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ajanacek/)
[![Location](https://img.shields.io/badge/Location-Prague,_Czech_Republic-6c6262?style=for-the-badge&logo=googlemaps&logoColor=white)](https://www.google.com/maps/place/Prague)

Personal website and curriculum vitae of **Aleš Janáček**, Full-Stack Web Developer (**TypeScript, React, Astro & Supabase**) with 6+ years of commercial experience building, automating, and supporting corporate websites, internal web applications, and cloud-backed business systems. Based in Prague, Czech Republic (Czech C1 · English C1).

---

## 🚀 Live Website & Resume
- **Interactive Portfolio & CV:** [English](https://svitovan.github.io/?lang=en) · [Čeština](https://svitovan.github.io/?lang=cs) (`svitovan.github.io`)
- **PDF (2 pages, A4):** [English](CV-Ales-Janacek.pdf) · [Čeština](CV-Ales-Janacek-cs.pdf) (built from [cv-template.html](cv-template.html) / [cv-template-cs.html](cv-template-cs.html))
- **Markdown:** [English](CV-Ales-Janacek.md) · [Čeština](CV-Ales-Janacek-cs.md)

## 🛠️ Technical Skills & Stack
- **Frontend:** React, TypeScript, JavaScript (ES6+), TanStack Query, Astro, HTML5, CSS3, Tailwind CSS, Bootstrap, WordPress, jQuery
- **Backend & Data:** Supabase, PostgreSQL, REST APIs, SQL, SharePoint
- **DevOps & Infrastructure:** Git, GitHub Actions, Docker, Linux, Bash, Microsoft Azure (Azure Repos, Azure Pipelines, Azure Static Web Apps), PowerShell
- **AI & Automation:** AI-assisted development (Antigravity, Codex, Claude Code), agentic coding workflows, prompt design & output validation, Power Automate, SharePoint Workflows

## 🌟 Key Highlights
- **CupHere (Live Product):** Built and launched a live location-based **React & TypeScript** web app ([cuphere.com](https://cuphere.com)) for coordinating nearby coffee meetups with geolocation, Supabase Auth, real-time updates, RLS, PWA/Workbox, and automated GitHub Actions deployment, leveraging AI coding agents across prototyping, refactoring, and validation.
- **Corporate Cloud Modernization:** Migrated the corporate website ([Euro-Center Holding SE](https://www.euro-center.com)) from Dockerized WordPress to **Astro** with **Azure Repos** and automated **Azure Pipelines** deployment to **Azure Static Web Apps**; rebuilt the interactive network map in vanilla JavaScript (`Euro-Center Network` & `Medical Network`) and achieved desktop PageSpeed Insights scores of **98 Performance**, **97 Accessibility**, **96 Best Practices**, and **100 SEO**.
- **Docker & Infrastructure:** Containerized the corporate WordPress site with Docker on a dedicated Linux server in the DMZ, migrated it between servers, and maintained the hosting environment.
- **Enterprise Solutions & Automation:** Developed a SharePoint-based Global Inventory system adopted across 12 international offices, built internal JS/HTML/CSS reporting tools, and automated employee onboarding and operational workflows with Power Automate.
- **Gym Tracker (PWA):** Built a mobile-first [strength-training PWA](https://strong-sable-3c4cb9.netlify.app/) ([GitHub](https://github.com/Svitovan/gym-tracker)) with TypeScript, Vite, IndexedDB session/timer persistence, and Service Worker offline caching.
- **Specialized E-Commerce Platform:** Engineered a responsive B2C e-shop ([Achatina](https://www.achatina.com.ua)) with dynamic catalog navigation, species filtering, interactive media galleries, and client-side order form validation.
- **Earlier Leadership & Operational Experience:** Led Auction House “Kleynod” as Chief Executive & Expert, coordinated UEFA Euro 2012 preparations as Chief Specialist at the Kyiv City State Administration, worked in retail sales at the Official Ferrari Store, and provided technical support at Apple.

## 🖥️ Featured Project Showcases

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong><a href="https://cuphere.com">CupHere</a></strong><br />
      <sub>React · TypeScript · TanStack Query · Supabase · PostgreSQL</sub><br /><br />
      <a href="https://cuphere.com">
        <img src="assets/cuphere-icon.png" alt="CupHere Icon" width="160" />
      </a>
    </td>
    <td width="50%" align="center" valign="top">
      <strong><a href="https://www.euro-center.com">Euro-Center Holding SE</a></strong><br />
      <sub>Astro · Azure Pipelines · Azure Static Web Apps · Vanilla JS Map</sub><br /><br />
      <a href="https://www.euro-center.com">
        <img src="assets/euro-center-preview.webp" alt="Euro-Center Preview" width="100%" />
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong><a href="https://strong-sable-3c4cb9.netlify.app/">Gym Tracker PWA</a></strong><br />
      <sub>TypeScript · Vite · IndexedDB · Service Worker</sub><br /><br />
      <a href="https://strong-sable-3c4cb9.netlify.app/">
        <img src="assets/gym-tracker-preview.webp" alt="Gym Tracker Preview" width="100%" />
      </a>
    </td>
    <td width="50%" align="center" valign="top">
      <strong><a href="https://www.achatina.com.ua">Achatina E-Commerce Store</a></strong><br />
      <sub>JavaScript · E-Commerce UX · Catalog &amp; Filtering · WordPress</sub><br /><br />
      <a href="https://www.achatina.com.ua">
        <img src="assets/achatina-preview.webp" alt="Achatina Preview" width="100%" />
      </a>
    </td>
  </tr>
</table>

## ⚡ Engineering & Architecture Features
- **Bilingual Localization Engine (`EN` / `CS`):** Client-side i18n via [`scripts/i18n.js`](scripts/i18n.js) supporting URL parameters (`?lang=en` / `?lang=cs`), browser language detection, `localStorage` persistence, and zero-FOUC early initialization.
- **Responsive WebP Image Delivery:** Hero avatar served in WebP (`red-176.webp`, `red-352.webp` with 1x/2x `srcset`) alongside optimized JPEG fallbacks, with `<link rel="preload">` and `fetchpriority="high"` for fast LCP.
- **Dark Mode Engine:** Manual theme switcher with SVG Sun/Moon animations, system preference auto-detection (`prefers-color-scheme`), `localStorage` persistence, and early boot script.
- **Interactive macOS-Style Browser Mockups:** Native CSS project previews showcasing corporate metrics and live links.
- **Linked Data Graph (Schema.org JSON-LD):** 8 interconnected `@graph` entities (`WebSite`, `ProfilePage`, `ImageObject`, `Person`, `WebApplication` for CupHere, `CreativeWork` for Euro-Center & Achatina, and `SoftwareSourceCode` for Gym Tracker).
- **Synchronized Multi-Format CV:** Shared EN/CS content across the live site, print HTML/CSS templates, 2-page Headless Chrome PDFs, and Markdown files.
- **Automated CI/CD Quality Gate:** GitHub Actions workflow ([`ci.yml`](.github/workflows/ci.yml)) running [`scripts/validate.js`](scripts/validate.js) to verify JSON-LD integrity and all 20 required assets on every push.

## 📬 Contact
- **Email:** [jana4ek@gmail.com](mailto:jana4ek@gmail.com)
- **Phone:** +420 776 677 173
- **LinkedIn:** [linkedin.com/in/ajanacek](https://www.linkedin.com/in/ajanacek/)
- **GitHub:** [@Svitovan](https://github.com/Svitovan)
