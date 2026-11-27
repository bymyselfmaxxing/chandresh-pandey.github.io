---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: false
---

<div class="project-list">
  <article class="project-entry">
    <header class="project-entry__header">
      <h2>Text-Guided Image Segmentation</h2>
      <p class="project-subtitle">PromptSeg · CLIPSeg and LoRA</p>
    </header>
    <p class="project-summary">PromptSeg can find drywall cracks or taping joints from a short text prompt. I built a pipeline to turn COCO polygons and boxes into segmentation masks, then adapted CLIPSeg with LoRA.</p>
    <figure class="project-visual">
      <img src="{{ '/images/projects/promptseg-qualitative.jpg' | relative_url }}" alt="PromptSeg comparison of construction images, reference masks, and model predictions" loading="lazy">
      <figcaption>Example predictions compared with the reference masks.</figcaption>
    </figure>
    <div class="project-detail-grid">
      <section><h3>How it works</h3><p>The model uses both an image and a text prompt, so the same setup can target different parts of an image. Training used binary cross-entropy and Dice loss.</p></section>
      <section><h3>Results</h3><p>The LoRA model reached 0.468 mIoU with about 995K trainable parameters, roughly 0.6% of the 159M-parameter model. Full fine-tuning reached 0.530 mIoU. A more specific prompt, “segment wall crack,” reached 0.6851 test mIoU.</p></section>
    </div>
    <p class="project-stack">Python · PyTorch · OpenCV · CLIPSeg · LoRA</p>
    <a class="text-link" href="https://github.com/chandresh080/promptseg">View PromptSeg on GitHub <span aria-hidden="true">↗</span></a>
  </article>

  <article class="project-entry">
    <header class="project-entry__header">
      <h2>LLM Behavioral Drift Monitor</h2>
      <p class="project-subtitle">A dashboard for changes in model responses</p>
    </header>
    <p class="project-summary">This service sends the same prompts to models over time and flags changes in their responses. It works without labelled examples. An alert means answers have changed; it does not by itself mean they have become worse.</p>
    <figure class="project-visual">
      <img src="{{ '/images/projects/llm-drift-monitor-dashboard.jpg' | relative_url }}" alt="LLM drift monitor dashboard showing model status, checks, and alerts" loading="lazy">
      <figcaption>The dashboard shows recent checks, model status, and alerts.</figcaption>
    </figure>
    <div class="project-detail-grid">
      <section><h3>What it checks</h3><p>For each response, it tracks length, availability, simple refusal and repetition signals, and a sentence embedding. Statistical tests compare matched sets of prompts and check for changes in response length, availability, and meaning.</p></section>
      <section><h3>How it runs</h3><p>Each cycle checks 40 prompts against three reference cycles. The system adjusts for multiple statistical tests and requires a change to persist across two cycles before raising an alert. It uses FastAPI, SQLite or PostgreSQL, MLflow, and Docker, with adapters for Ollama, Gemini, and Groq.</p></section>
    </div>
    <div class="project-result">
      <p class="eyebrow">Simulation results</p>
      <p>In synthetic tests, at least one detector flagged 4.5% of 1,000 no-change trials. The alert system detected all combined shifts across 200 simulated sequences; 1.5% of 200 no-change sequences raised a false alert. These results come from simulations, not production use.</p>
    </div>
    <p class="project-stack">Python · SciPy · FastAPI · MLflow · SQLite · PostgreSQL · Docker</p>
    <p><a class="text-link" href="https://github.com/chandresh080/llm-drift-monitor">View the project on GitHub <span aria-hidden="true">↗</span></a> · <a class="text-link" href="https://llm-drift-monitor-api.onrender.com">Open the dashboard <span aria-hidden="true">↗</span></a></p>
  </article>

  <article class="project-entry">
    <header class="project-entry__header">
      <h2>Off-Policy Evaluation</h2>
      <p class="project-subtitle">Open Bandit Dataset</p>
    </header>
    <p class="project-summary">This project compares ways to estimate how a recommendation policy might perform using logged bandit data, without first running it live.</p>
    <div class="project-detail-grid">
      <section><h3>Methods</h3><p>It implements inverse propensity weighting (IPW), self-normalized IPW (SNIPW), the direct method (DM), and the doubly robust (DR) estimator.</p></section>
      <section><h3>Evaluation and limits</h3><p>Estimators were compared on synthetic data with different levels of policy overlap and reward-model error, then tested on the Open Bandit Dataset against an on-policy reference. Estimates depend on the quality of the logged propensities and modelling assumptions, so results vary by setting.</p></section>
    </div>
    <p class="project-stack">Python · NumPy · MLflow · Docker</p>
    <a class="text-link" href="https://github.com/chandresh080">Browse GitHub projects <span aria-hidden="true">↗</span></a>
  </article>
</div>
