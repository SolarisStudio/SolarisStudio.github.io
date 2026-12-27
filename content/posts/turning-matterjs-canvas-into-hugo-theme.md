---
title: "Turning a Matter.js Canvas into a Dynamic Hugo Theme"
slug: "turning-matterjs-canvas-into-hugo-theme"
kind: "post"
status: "publish"
date: "2026-12-10"
author: "Elena Vance"
category: "Articles"
tags: "Hugo, Matter.js, GSAP"
excerpt: "How we mapped the 4-column GSAP navigation reveal and floating rigid-body cards directly onto hugo.toml menus and site parameters."
layout: "uic-post"
---

Static site generators are often associated with predictable header-and-sidebar blogs. Yet Hugo's Go templates give us complete control over the DOM without sacrificing millisecond build times.

## Preserving the Physics Stage

The home template keeps the exact **Matter.js** rigid-body simulation and **GSAP** clip-path reveal from the base template. Instead of hardcoding links in HTML, `layouts/index.html` iterates over `site.Menus.main`:

```glang
{{ range site.Menus.main }}
  <div class="col">
    <div class="line"><p>{{ .Name }}</p></div>
    {{ range .Children }}
      <div class="line"><p><a href="{{ .URL }}">{{ .Name }}</a></p></div>
    {{ end }}
  </div>
{{ end }}
```

## Why Parent-Child Menus Fit Multi-Column Navigation

By treating each top-level `[[menus.main]]` entry as a column heading and each child entry as a revealed line item, editors can reorganize site navigation purely from `hugo.toml`.

> Every column heading remains visually grounded while child items route directly to rendered Markdown pages and blog dispatches.
