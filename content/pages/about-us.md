---
title: "About Us"
slug: "about-us"
kind: "page"
status: "publish"
date: "2026-12-17"
author: "solaris"
category: "Pages"
excerpt: " Who are we? Solaris Software Studio is a software engineering startup focused on building modern, reliable, and high-performance systems. Founded by a team of computer science graduates, we combine fresh technical rigor with a commitment to clean architecture and dependable software. "
layout: "uic-page-plain"
custom_css: |
  .about-us-hero {
    display: flex;
    flex-direction: row;
    width: 100%;
    gap: 5rem;
  }
  
  .about-us-hero > img {
     width: 50%;
     translate: -250% 0px;
     animation: 1s slide_in ease-out forwards;
  }
  
  @keyframes slide_in {
    to {
     translate: 0px 0px;
    }
  }
  
  @media (max-width: 768px) {
  .about-us-hero {
    display: flex;
    flex-direction: column;
    width: 100%;
  }
  .about-us-hero > img {
     width: 100%;
  }
  }
---

<div class="about-us-hero">
<img src="/uploads/images/SolarisLogo.png"/>
  <div>
    <h2>Who are we?</h2>
    <p><strong>Solaris Software Studio</strong> is a software engineering startup focused on building modern, reliable, and high-performance systems.</p>
    <p>Founded by a team of computer science graduates, we combine fresh technical rigor with a commitment to clean architecture and dependable software.</p>
</div>

</div>
