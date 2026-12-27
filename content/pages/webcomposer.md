---
title: "WebComposer"
slug: "webcomposer"
kind: "page"
status: "publish"
date: "2026-12-27"
author: "solaris"
category: "Pages"
excerpt: "A Hugo-inspired static site builder for crafting fast, structured websites with reusable layouts, JSON collections, and clean static exports."
layout: "uic-page"
---

# WebComposer

**WebComposer** is Solaris Software Studio's static site builder designed for teams and developers who want the speed and simplicity of Hugo with a streamlined, structured publishing workflow. It turns Markdown content, JSON data collections, and modular HTML templates into fast, self-contained static websites.

## Core Capabilities

- **Modular Templates & Components** — Compose sites from reusable layouts, partials, and parameterized components with clear props defaults.
- **Structured JSON Collections** — Manage navigation menus, footer links, feature cards, and site settings inside clean flat JSON datasets under `data/`.
- **Markdown Content Workflow** — Write pages and blog posts using familiar Markdown and frontmatter, with per-page custom CSS when a layout calls for bespoke styling.
- **Static Export & Asset Pipeline** — Generate plain HTML, CSS, JavaScript, and media ready to deploy directly to GitHub Pages or any static web host.
- **Change Tracking & Git Publishing** — Keep an auditable record of content, template, data, and build updates alongside a standard Git repository workflow.

## How a WebComposer Site Is Organized

- `uicomposer.toml` — Site title, tagline, base URL, default layout, global stylesheet, and output directory.
- `content/pages/` & `content/posts/` — Markdown source files for standalone pages and blog articles.
- `data/` — JSON collections exposed directly to templates via `collections.<slug>`.
- `layouts/` — Page templates, reusable partials, and parameterized components.
- `assets/` & `uploads/` — Stylesheets, scripts, and uploaded media copied cleanly on export.

## Built for Real Production Sites

This very website is built and exported with WebComposer—combining an interactive Matter.js + GSAP home stage with dark editorial blog templates, parent-child navigation powered by `data/footer.json`, and zero runtime backend dependencies.

## Get Started with WebComposer

Need help installing WebComposer, designing a custom theme, or migrating an existing site? Visit our [Web Development](web-development.html) page or reach out through [Contact](contact.html) to talk with the studio.
