# HTML Module — Front-End Web Development Journey

A complete record of my **HTML5 learning module**, covering core web foundations, semantic architecture, accessibility, forms, tables, multimedia, SVG, and **10 progressive HTML-only projects** (built strictly with **no CSS and no JavaScript**).

> **Note:** This module is part of a broader Front-End Web Development roadmap covering **HTML → CSS → JavaScript → Bootstrap → ReactJS**.

---

## Module Status Overview

| Component | Planned | Completed | Status |
| :--- | :---: | :---: | :--- |
| Lectures & Concepts | 7 | 7 | ✅ Completed |
| Practice Assignments | 7 | 7 | ✅ Completed |
| HTML-Only Projects | 10 | 10 | ✅ Completed & Reviewed |
| HTML Interview Preparation | Ongoing | Pending | ⏳ Next Step |

---

## Lecture Roadmap (Lectures 01–07)

| \# | Lecture Title | Key Topics Covered | Assignment |
| :---: | :--- | :--- | :--- |
| 01 | **Basic Document Structure** | Internet, WWW, browsers, `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>` | My First Web Page |
| 02 | **Elements, Tags & Formatting** | Headings, paragraphs, attributes, `<strong>`, `<em>`, `<del>`, `<ins>`, `<mark>` | My Personal Info |
| 03 | **Links, Images, Paths & Lists** | Anchor links, `mailto:`, `target="_blank"`, relative paths, `<img>`, `<ul>`, `<ol>`, `<dl>` | My Personal Website |
| 04 | **HTML Tables & Forms** | `<thead>`, `<tbody>`, `<tfoot>`, `scope`, `colspan`, inputs, `<select>`, `<textarea>`, buttons | Student Registration & Results |
| 05 | **Semantic HTML & Page Structure** | `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` | Tech Academy — Semantic Website |
| 06 | **Meta Tags, SEO, Accessibility & Iframes** | Viewport, meta description, SEO basics, `alt`, `<iframe>`, HTML entities (`&copy;`, `&reg;`) | Improve Tech Academy Info Page *(88/100)* |
| 07 | **Multimedia & Advanced HTML5** | Audio, video, captions (`<track>`), `<svg>`, HTML-level `<canvas>` | Advanced HTML5 Learning Showcase |

---

## HTML-Only Projects Portfolio (10 Projects)

All projects below were built using **pure HTML5 only** (zero CSS, zero JavaScript).

| \# | Project Name | Live Focus / Key Implementation | Score |
| :---: | :--- | :--- | :---: |
| 01 | **Personal Profile Page** | Core document structure, headings, bio, lists, and image | Reviewed |
| 02 | **CV or Resume** | Structured resume layout with semantic formatting and sections | Reviewed |
| 03 | **Tech Academy Website** | Multi-section academy site with navigation and content organization | Reviewed |
| 04 | **Course Registration** | Interactive HTML form controls, labels, selects, and validation attributes | Reviewed |
| 05 | **Student Result & Marks Sheet** | Structured data tables with headers, body, footer, and cell spanning | Reviewed |
| 06 | **Recipe Book Website** | Ordered/unordered lists, descriptions, and structured content pages | Reviewed |
| 07 | **Travel & Tourism Website** *(Mahrus Travels)* | 4-page site (`index`, `locations`, `contact`, `about`), forms, external links | **82 / 100** |
| 08 | **HTML Multimedia Gallery** *(MusicLover)* | 4-page site with `<audio>`, `<video>`, `poster`, `<track>` captions, and 7 inline `<svg>` shapes | **88 / 100** |
| 09 | **Only Library Website** *(BookVerse)* | 5-page site with book catalogue, PDF links, lazy-loaded images, membership `<fieldset>` form | **91 / 100** |
| 10 | **Complete Education Website** *(MA Digital Academy)* | 9-page capstone site with unique SEO meta tags, favicon, course pages, instructors, registration & contact forms | **90 / 100** |

---

## Key Concepts & Best Practices Learned

* **Document & SEO Essentials:** Every page uses `<!DOCTYPE html>`, `lang="en"`, UTF-8 charset, proper `viewport` (`width=device-width, initial-scale=1.0`), a unique `<title>`, and a page-specific `<meta name="description">`.
* **Semantic Architecture:**
  * Keep `<h1>` inside `<header>` and **outside** `<nav>`.
  * Wrap navigation links cleanly in `<nav><ul><li>...</li></ul></nav>`.
  * Use `<section>` for thematic groupings and `<article>` for self-contained content (both nestings are valid depending on content meaning).
* **Accessibility & Security:**
  * Always pair form controls with matching `<label for="...">` and `id`.
  * Group radio buttons and checkboxes inside `<fieldset>` with `<legend>`.
  * Include `alt` text on images and `<track kind="captions">` on videos.
  * Add `rel="noopener noreferrer"` on external links using `target="_blank"`.
* **Media & Performance:**
  * Include `width`, `height`, and `loading="lazy"` on below-the-fold images.
  * Use `preload="metadata"` and fallback text inside `<audio>` and `<video>` elements.
  * Avoid spaces in media/file names (prefer hyphens `-` or underscores `_`).
* **Common Pitfalls to Avoid (Review Takeaways):**
  * Double-check file names to prevent broken links (e.g., typo in `javascript-course.html`).
  * Never place `<br>` tags inside `<select>`.
  * Use `placeholder="..."` on `<textarea>` instead of putting hint text as the element's value.
  * Avoid obsolete attributes like `frameborder="0"` and `<ul type="square">` (handle styling in CSS).

---

## Suggested Repository Structure

```text
html-module/
├── README.md
├── lectures/
│   ├── lecture-01-structure/
│   ├── lecture-02-formatting/
│   ├── lecture-03-links-images-lists/
│   ├── lecture-04-tables-forms/
│   ├── lecture-05-semantic-html/
│   ├── lecture-06-meta-seo-accessibility/
│   └── lecture-07-multimedia-advanced-html5/
└── projects/
    ├── 01-personal-profile/
    ├── 02-cv-resume/
    ├── 03-tech-academy/
    ├── 04-course-registration/
    ├── 05-student-result-marks-sheet/
    ├── 06-recipe-book/
    ├── 07-travel-tourism-mahrus-travels/
    ├── 08-multimedia-gallery-musiclover/
    ├── 09-library-bookverse/
    └── 10-education-website-ma-digital-academy/
```

---

## What's Next?

1. **HTML Interview Questions & Preparation** (final milestone before leaving the HTML module)
2. **CSS Module** — 21 lectures, 30 HTML+CSS projects *(no JavaScript)*, and CSS interview prep
3. **JavaScript Module** — 30 lectures, 45 HTML+CSS+JS projects *(no frameworks)*, and JS interview prep
4. **Bootstrap** — 10 projects *(5 with JavaScript)* and interview prep
5. **ReactJS** — 20 projects and interview prep