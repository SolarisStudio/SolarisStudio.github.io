---
title: "Our Team"
slug: "our-team"
kind: "page"
status: "publish"
date: "2026-12-01"
author: "solaris"
category: "Pages"
excerpt: |
  The Engineers Behind Solaris Solaris Software Studio was founded by a tight-knit group of computer science graduates who share a simple belief: great software should be fast, reliable, and built with care.
  Modern, Safe &amp; Blazingly Fast We engineer resilient software systems built for real-world performance.
  Built on Computer Science Rigor Clean architecture and predictable code from day one.
  Work Directly With the Builders No agency red tape—just focused engineering from prototype to production.

layout: "uic-page-plain"
custom_css: |
  .slideshow {
    position: relative;
    width: 100%;
    height: 300px;
    overflow: hidden;
    border-radius: 12px;
    background-color: #0f172a;
  }
  
  /* Individual Slide Container */
  .slide {
    position: absolute;
    inset: 0;
    opacity: 0;
    animation: slideFade 15s infinite;
  }
  
  .slide img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }
  
  /* Dark bottom gradient so white text stays legible over any image */
  .slide::after {
    content: "";
    position: absolute;
    inset: 0;
    background: linear-gradient(
      to top,
      rgba(0, 0, 0, 0.8) 0%,
      rgba(0, 0, 0, 0.3) 45%,
      rgba(0, 0, 0, 0) 100%
    );
    z-index: 1;
  }
  
  /* Lower, Left-Aligned Text Overlay */
  .slide-content {
    position: absolute;
    bottom: 2.5rem;
    left: 2.5rem;
    right: 2.5rem;
    max-width: 600px;
    text-align: left;
    color: #ffffff;
    z-index: 2;
    opacity: 0;
    animation: textReveal 15s infinite;
  }
  
  .slide-content h2 {
    margin: 0 0 0.5rem 0;
    font-size: 2rem;
    line-height: 1.2;
  }
  
  .slide-content p {
    margin: 0;
    font-size: 1.05rem;
    line-height: 1.5;
    color: rgba(255, 255, 255, 0.9);
  }
  
  /* Staggered Delays (5s per slide across a 15s total loop) */
  .slide:nth-child(1),
  .slide:nth-child(1) .slide-content {
    animation-delay: 0s;
  }
  
  .slide:nth-child(2),
  .slide:nth-child(2) .slide-content {
    animation-delay: 5s;
  }
  
  .slide:nth-child(3),
  .slide:nth-child(3) .slide-content {
    animation-delay: 10s;
  }
  
  /* Slide Crossfade Keyframes */
  @keyframes slideFade {
    0% {
      opacity: 0;
    }
    6% {
      opacity: 1;
    }
    33.33% {
      opacity: 1;
    }
    39.33% {
      opacity: 0;
    }
    100% {
      opacity: 0;
    }
  }
  
  /* Text Slide-Up & Fade Animation */
  @keyframes textReveal {
    0%, 3% {
      opacity: 0;
      transform: translateY(24px);
    }
    10% {
      opacity: 1;
      transform: translateY(0);
    }
    31% {
      opacity: 1;
      transform: translateY(0);
    }
    36% {
      opacity: 0;
      transform: translateY(-8px);
    }
    100% {
      opacity: 0;
      transform: translateY(24px);
    }
  }
  
  /* Responsive adjustments for mobile */
  @media (max-width: 640px) {
    .slideshow {
      height: 380px;
    }
  
    .slide-content {
      bottom: 1.5rem;
      left: 1.5rem;
      right: 1.5rem;
    }
  
    .slide-content h2 {
      font-size: 1.5rem;
    }
  }
---

## The Engineers Behind Solaris

**Solaris Software Studio** was founded by a tight-knit group of computer science graduates who share a simple belief: great software should be fast, reliable, and built with care.

<div class="slideshow">
<div class="slide">
    <img src="/uploads/images/Logo+Wordmark.png" alt="Modern systems engineering">
    <div class="slide-content">
      <h2>Modern, Safe &amp; Blazingly Fast</h2>
      <p>We engineer resilient software systems built for real-world performance.</p>
</div>

</div>

<div class="slide">
<img src="/uploads/images/Logo+Wordmark.png" alt="Clean software architecture">
    <div class="slide-content">
      <h2>Built on Computer Science Rigor</h2>
      <p>Clean architecture and predictable code from day one.</p>
</div>

</div>

<div class="slide">
<img src="/uploads/images/Logo+Wordmark.png" alt="Direct engineering collaboration">
    <div class="slide-content">
      <h2>Work Directly With the Builders</h2>
      <p>No agency red tape—just focused engineering from prototype to production.</p>
</div>

</div> </div>
