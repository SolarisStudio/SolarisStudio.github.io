---
title: "Structuring Pages, Menus, and Archetypes for Editorial Teams"
slug: "structuring-pages-menus-and-archetypes"
kind: "post"
status: "publish"
date: "2026-11-21"
author: "Sora Lindqvist"
tags: "Hugo, Workflow, Markdown"
excerpt: "Using Hugo archetypes and TOML frontmatter to keep multi-author blogs and landing pages consistent."
layout: "uic-post"
---

Archetypes let contributors scaffold new articles with pre-populated frontmatter in a single command:

```bash
hugo new content blog/my-new-article.md
```

## Frontmatter Conventions

1. Keep `summary` to one concise sentence for the blog index.
2. Assign clear `tags` so readers can filter essays by topic.
3. Link pillar pages into `[[menus.main]]` columns so visitors discover them directly from the dropped navigation tray.
