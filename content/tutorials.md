+++
title = "Tutorials"
slug = "tutorials"
date = "2026-12-09"
draft = false
summary = "Step-by-step guides for customizing menus, cards, and Markdown content in Hugo."
+++

# Tutorials

Learn how to extend the FeedBack Hugo theme in minutes.

## Adding a Navigation Column

Open `hugo.toml` and add a parent entry under `[[menus.main]]` with an `identifier`, then attach child links with `parent = "<identifier>"`.

```toml
[[menus.main]]
  identifier = "journal"
  name = "Journal"
  weight = 50

[[menus.main]]
  parent = "journal"
  name = "Dispatches"
  url = "/blog/"
  weight = 1
```
