---
layout: archive
title: "Experience"
permalink: /experience/
author_profile: false
---

<div class="page-intro page-intro--plain">
  <p class="eyebrow">Experience and education</p>
  <h2>Applied ML work grounded in research and engineering.</h2>
  <p>Professional roles and education, with the methods and measured outcomes that define each chapter.</p>
</div>

<section class="experience-section" aria-labelledby="industry-heading">
  <header class="section-heading"><p class="eyebrow">Industry</p><h2 id="industry-heading">Professional experience</h2></header>

  <article class="role-entry">
    <div class="role-entry__heading">
      <div><p class="role-entry__date">March 2026 to September 2026 · Bengaluru, India</p><h3>Applied Scientist Intern</h3><p class="role-entry__org">Amazon India · Amazon Music</p></div>
      <img class="role-entry__mark" src="{{ '/images/portfolio/amazon_logo.jpeg' | relative_url }}" alt="Amazon logo">
    </div>

    <section class="workstream">
      <p class="workstream__label">Speech and audio · SyncCorrection</p>
      <h4>Lyric-audio alignment at catalogue scale</h4>
      <p>Built an end-to-end deep-learning model from scratch to correct lyric timestamps across a multi-million-track library. Added posterior calibration, boundary-aware supervision, and confidence-based safety routing so predictions could pass through automated quality gates.</p>
      <ul class="result-list">
        <li><strong>85 ms</strong><span>Median onset error</span></li>
        <li><strong>97.1%</strong><span>Of line starts within 500 ms</span></li>
        <li><strong>About 26%</strong><span>Projected reduction in ticket volume</span></li>
      </ul>
    </section>

    <section class="workstream">
      <p class="workstream__label">Recommendation and ranking · FactRanker</p>
      <h4>Evidence-based annotation for ranking</h4>
      <p>Developed a dual-LLM annotation pipeline to convert hundreds of thousands of items from single-label to multi-label data. Evaluated seven models against evidence-based criteria and selected the strongest model at 73% evidence precision, 21 percentage points above the single-model baseline.</p>
      <p>Reworked the ranking reward signal using cleaned labels across millions of logged interactions and added three ranking features. Production measurements showed 40% lower content repetition and 25% higher diversity.</p>
    </section>
  </article>

  <article class="role-entry">
    <div class="role-entry__heading">
      <div><p class="role-entry__date">November 2022 to September 2023</p><h3>Data Engineer Intern</h3><p class="role-entry__org">Gramrite Solutions</p></div>
      <img class="role-entry__mark" src="{{ '/images/portfolio/gramrite.jpeg' | relative_url }}" alt="Gramrite Solutions logo">
    </div>
    <div class="workstream">
      <p class="workstream__label">Classification · Data collection · Analysis</p>
      <h4>Smart IVR and data workflows</h4>
      <p>Built a supervised classifier to predict Smart IVR categories from keypad interaction data. Engineered input features and reached approximately 91% accuracy. Also contributed to web scraping and data collection, then used data visualization to support analysis and reporting.</p>
    </div>
  </article>
</section>

<section class="experience-section education-section" aria-labelledby="education-heading">
  <header class="section-heading"><p class="eyebrow">Education</p><h2 id="education-heading">Research and engineering foundations</h2></header>
  <article class="education-entry">
    <img class="education-entry__mark" src="{{ '/images/portfolio/dtu.jpeg' | relative_url }}" alt="Delhi Technological University logo">
    <p class="role-entry__date">2024 to 2026 · Delhi, India</p>
    <h3>M.Tech by Research, Computer Science and Engineering</h3>
    <p class="role-entry__org">Delhi Technological University</p>
    <p>Research-oriented graduate degree in computer science. CGPA: 7.9/10. The final phase of the degree overlapped with the Amazon Music internship from March to September 2026.</p>
  </article>
  <article class="education-entry">
    <img class="education-entry__mark" src="{{ '/images/portfolio/utu.jpeg' | relative_url }}" alt="Uttarakhand Technical University emblem">
    <p class="role-entry__date">2018 to 2022</p>
    <h3>B.Tech, Electronics and Communication Engineering</h3>
    <p class="role-entry__org">Govind Ballabh Pant Institute · Uttarakhand Technical University</p>
    <p>Specialization in Intelligent Systems.</p>
  </article>
</section>
