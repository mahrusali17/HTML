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

---

## Lecture Roadmap (Lectures 01–07)

| \# | Lecture Title | Key Topics Covered | Assignment |
| :---: | :--- | :--- | :--- |
| 01 | **Basic Document Structure** | Internet, WWW, browsers, `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>` | My First Web Page |
| 02 | **Elements, Tags & Formatting** | Headings, paragraphs, attributes, `<strong>`, `<em>`, `<del>`, `<ins>`, `<mark>` | My Personal Info |
| 03 | **Links, Images, Paths & Lists** | Anchor links, `mailto:`, `target="_blank"`, relative paths, `<img>`, `<ul>`, `<ol>`, `<dl>` | My Personal Webpage |
| 04 | **HTML Tables & Forms** | `<thead>`, `<tbody>`, `<tfoot>`, `scope`, `colspan`, inputs, `<select>`, `<textarea>`, buttons | Student Registration & Results |
| 05 | **Semantic HTML & Page Structure** | `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` | Tech Academy — Semantic Website |
| 06 | **Meta Tags, SEO, Accessibility & Iframes** | Viewport, meta description, SEO basics, `alt`, `<iframe>`, HTML entities (`&copy;`, `&reg;`) | Tech Academy — SEO |
| 07 | **Multimedia & Advanced HTML5** | Audio, video, captions (`<track>`), `<svg>`, HTML-level `<canvas>` | Multimedia & Advanced HTML5 |

---

## HTML-Only Projects Portfolio (10 Projects)

All projects below were built using **pure HTML5 only** (zero CSS, zero JavaScript).

| \# | Project Name | Live Focus / Key Implementation | Score |
| :---: | :--- | :--- | :---: |
| 01 | **Personal Profile Page** | Core document structure, headings, bio, lists, and image | **90 / 100** |
| 02 | **CV or Resume** | Structured resume layout with semantic formatting and sections | **93 / 100** |
| 03 | **Tech Academy Website** | Multi-section academy site with navigation and content organization | **89 / 100** |
| 04 | **Course Registration** | Interactive HTML form controls, labels, selects, and validation attributes | **97 / 100** |
| 05 | **Student Result & Marks Sheet** | Structured data tables with headers, body, footer, and cell spanning | **95 / 100** |
| 06 | **Recipe Book Website** | Ordered/unordered lists, descriptions, and structured content pages | **88 / 100** |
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
│   ├── Lecture01 - Basic Document Structure/
│   ├── Lecture02 - HTML Elements, Tags, Attributes, Headings, Paragraphs & Text Formatting/
│   ├── Lecture03 - Links, Images, Paths & Lists/
│   ├── Lecture04 - HTML Tables & Forms/
│   ├── Lecture05 - Semantic Html & Page Structure/
│   ├── Lecture06 - Meta Tags, SEO Basics, Accessibility, Iframes, Entities/
│   └── Lecture07 - Multimedia & Advanced HTML 5/
├── assignments/
│   ├── Assignment01 - My First Web Page/
│   ├── Assignment02 - My Personal Info/
│   ├── Assignment03 - My Personal Webpage/
│   ├── Assignment04 - Student Registration & Results/
│   ├── Assignment05 - Tech Academy — Semantic Website/
│   ├── Assignment06 - Tech-Academy — SEO/
│   └── Assignment07 - Multimedia & Advanced HTML5/
└── projects/
    ├── Project 01 - Personal Profile Page/
    ├── Project 02 - CV or Resume/
    ├── Project 03 - Tech Academy Webpage/
    ├── Project 04 - Course Registration/
    ├── Project 05 - Student Result & Marks Sheet/
    ├── Project 06 - Recipe Book Website/
    ├── Project 07 - Travel & Tourism Website/
    ├── Project 08 - HTML Multimedia Gallery/
    ├── Project 09 - Online Library Website/
    └── Project 10 - Complete Education Website/
```
