+++
title = "Documentation"
slug = "documentation"
date = "2026-12-12"
draft = false
summary = "Reference guide for hugo.toml parameters, layouts, archetypes, and static assets."
+++

# Documentation

This template preserves the full Matter.js + GSAP interactive stage while mapping every menu column, page, and blog post to native Hugo templates.

## Directory Structure

- `hugo.toml` — Site configuration, hero parameters, 12 card coordinates, and 4-column menus.
- `layouts/index.html` — Interactive kinetic home stage driven by `site.Menus.main`.
- `layouts/_default/single.html` — Standard Markdown page layout.
- `layouts/blog/` — Archive list and single article templates.
- `content/blog/` — Markdown blog articles with TOML frontmatter.
