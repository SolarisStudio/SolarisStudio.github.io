+++
title = "About Us"
date = 2026-12-17T12:27:59+02:00
draft = false
summary = ""
css = """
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

"""

on_mobile_css = """
.about-us-hero {
  display: flex;
  flex-direction: column;
  width: 100%;
}
.about-us-hero > img {
   width: 100%;
}
"""
+++

<div class="about-us-hero">
  <img src="/src/assets/images/Logo+Wordmark.png"/>
  <div>
    <h2>Who are we?</h2>
    <p>
      <strong>Solaris Software Studio</strong> is a software engineering startup focused on building modern, reliable, and high-performance systems.
    </p>
    <p>
      Founded by a team of computer science graduates, we combine fresh technical rigor with a commitment to clean architecture and dependable software.
    </p>
  </div>
</div>



