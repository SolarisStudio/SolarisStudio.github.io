---
title: "Introducing WebComposer: Our Static Site Builder"
slug: "introducing-webcomposer"
kind: "post"
status: "publish"
date: "2026-12-27"
author: "Solaris Software Studio"
category: "Articles"
tags: "WebComposer, Static Sites, Tooling"
excerpt: "Why we built WebComposer, a Hugo-inspired static site builder combining modular templates, flat JSON collections, and straightforward static exports."
layout: "uic-post"
---

Modern websites do not always need a heavy database, plugin marketplace, or runtime server to feel expressive. We built **WebComposer** to bring the clarity of Hugo-style static publishing together with modular components and structured data collections.

## Why Another Static Site Builder?

When shipping studio sites and client launches, we wanted a workflow where developers could still write plain HTML, CSS, and JavaScript while editors could update pages, blog dispatches, navigation, and structured content without wrestling with complex build scripts.

WebComposer keeps the entire site legible on disk:

- **One config file:** `uicomposer.toml` defines site metadata, default layouts, global styles, and the export directory.
- **Plain Markdown content:** Pages live in `content/pages/` and articles live in `content/posts/`, complete with readable frontmatter.
- **Flat JSON datasets:** Collections in `data/` power dynamic menus, home cards, and site-wide settings directly inside templates.

## Reusable Templates Without Lock-In

Templates stay intentionally close to standard HTML. Layouts pull in shared partials and parameterized components using concise directives:

```html
<div class="content">
  {{ for col in collections.footer }}
    {{ if col.type == "column" }}
      {{< component "menu-column" heading="{{ col.label }}" heading_url="{{ col.url }}" >}}
    {{ end }}
  {{ end }}
</div>
```

Because a single JSON collection like `data/footer.json` can model both top-level headings and child links, updating site navigation no longer means keeping duplicated datasets in sync.

## Zero-Runtime Output

Every build compiles straight into static files inside `public/uicomposer/`—ready to host on GitHub Pages or any static server with fast page loads and a tiny operational footprint.

> Clean architecture starts with readable files: Markdown for prose, JSON for structured data, and plain HTML/CSS for presentation.

Explore the full overview on our new [WebComposer page](../pages/webcomposer.html), or [get in touch](../pages/contact.html) if you want WebComposer set up for your next site.
