---
title: "Choreographing Clip-Path Reveals Without Layout Thrash"
slug: "choreographing-clip-path-reveals"
kind: "post"
status: "publish"
date: "2026-11-08"
author: "Elena Vance"
tags: "GSAP, Performance"
excerpt: "Notes on pairing polygon clip-path transitions with Matter.js wall bounds across desktop and mobile viewports."
layout: "uic-post"
---

When the overlay transitions from full-bleed `polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%)` down to the lower 40% tray `polygon(5% 60%, 95% 60%, 95% 100%, 5% 100%)`, the Matter.js side walls align precisely with the 5% and 95% horizontal insets.

That alignment keeps tumbling cards visually contained inside the stone tray while the black upper stage reveals the four navigation columns.
