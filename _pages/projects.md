---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: false
---

<div class="page-intro page-intro--plain">
  <p class="eyebrow">Selected work</p>
  <h2>Projects built around practical questions.</h2>
  <p>These projects combine modelling, statistical evaluation, and implementation. Results are reported with the evaluation context that produced them.</p>
</div>

<div class="project-list">
  <article class="project-entry">
    <header class="project-entry__header">
      <p class="project-kicker">01 · Computer vision · Parameter-efficient fine-tuning</p>
      <h2>Text-Guided Image Segmentation</h2>
      <p class="project-subtitle">PromptSeg · CLIPSeg and LoRA for construction imagery</p>
    </header>
    <p class="project-summary">A text-conditioned segmentation pipeline for drywall cracks and taping joints. The workflow converts mixed COCO polygon and bounding-box annotations into masks, then adapts CLIPSeg with a shared LoRA setup.</p>
    <figure class="project-visual">
      <img src="{{ '/images/projects/promptseg-qualitative.jpg' | relative_url }}" alt="PromptSeg qualitative comparison of construction imagery, ground-truth masks, and model predictions" loading="lazy">
      <figcaption>Qualitative comparison of source imagery, annotations, and text-conditioned predictions.</figcaption>
    </figure>
    <div class="project-detail-grid">
      <section><h3>Problem and data</h3><p>Construction imagery contains visually different targets, including thin cracks and broad taping joints. Text prompts let one model switch between the target classes. A conversion pipeline normalizes COCO polygons and boxes into segmentation masks.</p></section>
      <section><h3>Model and training</h3><p>CLIPSeg provides image and text conditioning. LoRA adapters reduce the number of trainable parameters; training uses binary cross-entropy and Dice loss. The project also evaluates a fully fine-tuned model for comparison.</p></section>
    </div>
    <div class="project-result"><p class="eyebrow">Evaluation</p><p>Joint LoRA reached <strong>0.468 mIoU</strong> with approximately <strong>995K trainable parameters</strong>, about 0.6% of the 159M-parameter model. Full fine-tuning reached 0.530 mIoU. With the context-specific prompt “segment wall crack,” the LoRA model reached 0.6851 test mIoU.</p></div>
    <p class="project-stack">Python · PyTorch · OpenCV · CLIPSeg · LoRA</p>
    <a class="text-link" href="https://github.com/chandresh080/promptseg">View the PromptSeg repository <span aria-hidden="true">↗</span></a>
  </article>

  <article class="project-entry">
    <header class="project-entry__header">
      <p class="project-kicker">02 · LLM evaluation · Statistical monitoring</p>
      <h2>LLM Behavioral Drift Monitor</h2>
      <p class="project-subtitle">Monitoring response changes without labelled ground truth</p>
    </header>
    <p class="project-summary">A service for monitoring fixed canary prompts across Ollama, Gemini, and Groq. It detects changes in response distributions for review. A drift alert indicates a distribution change and does not by itself show that answer quality declined.</p>
    <figure class="project-visual">
      <img src="{{ '/images/projects/llm-drift-monitor-dashboard.jpg' | relative_url }}" alt="LLM Behavioral Drift Monitor dashboard with service health, detector results, and recent alerts" loading="lazy">
      <figcaption>Dashboard for probe history, detector results, and persistent alerts.</figcaption>
    </figure>
    <div class="project-detail-grid">
      <section><h3>Signals and tests</h3><p>Versioned probes capture response length, availability, rule-based refusal and repetition indicators, and sentence embeddings. Prompt-level tests compare matched windows using paired mean-length differences, a within-prompt permutation test for availability, and allocation-preserving permutation MMD for semantic change.</p></section>
      <section><h3>Monitoring architecture</h3><p>The hosted panel runs 40 fixed prompts per cycle, comparing three reference cycles with one current cycle. Benjamini-Hochberg correction is applied across the three inferential tests at α = 0.05. An alert requires a distribution trigger in two consecutive cycles. The service stores results in SQLite locally or PostgreSQL when configured, and uses MLflow for experiment tracking.</p></section>
    </div>
    <div class="project-result">
      <p class="eyebrow">Simulation evidence</p>
      <p>In the project's statistical audit simulations, any-detector flags occurred in 4.5% of 1,000 null trials. Combined-shift alert detection was 100% across 200 simulated alert sequences, with null alert false alarms in 1.5% of 200 sequences. These are synthetic benchmark results, not production guarantees or measurements from a live model.</p>
    </div>
    <p class="project-stack">Python · SciPy · FastAPI · sentence-transformers · MLflow · SQLite · PostgreSQL · Docker</p>
    <p><a class="text-link" href="https://github.com/chandresh080/llm-drift-monitor">View the Drift Monitor repository <span aria-hidden="true">↗</span></a> <span class="project-link-separator">·</span> <a class="text-link" href="https://llm-drift-monitor-api.onrender.com">Open the live dashboard <span aria-hidden="true">↗</span></a></p>
  </article>

  <article class="project-entry">
    <header class="project-entry__header">
      <p class="project-kicker">03 · Recommender systems · Causal evaluation</p>
      <h2>Off-Policy Evaluation</h2>
      <p class="project-subtitle">Estimator behaviour on the Open Bandit Dataset</p>
    </header>
    <p class="project-summary">An evaluation of estimators for comparing a recommendation policy with logged bandit feedback, where direct online experiments may be costly or unavailable.</p>
    <div class="project-detail-grid">
      <section><h3>Methods</h3><p>Implemented inverse propensity weighting (IPW), self-normalized IPW (SNIPW), the direct method (DM), and doubly robust (DR) estimation. The estimators combine logged actions, action propensities, observed rewards, and, for model-based methods, estimated reward functions.</p></section>
      <section><h3>Experimental method and limits</h3><p>Compared estimator behaviour across synthetic settings with varied policy overlap and reward-model misspecification, then evaluated on the Open Bandit Dataset using an on-policy reference. Estimates depend on propensity overlap and modelling assumptions; no single performance result is reported here because results vary by setting.</p></section>
    </div>
    <p class="project-stack">Python · NumPy · MLflow · Docker</p>
    <a class="text-link" href="https://github.com/chandresh080">Browse the author's GitHub profile <span aria-hidden="true">↗</span></a>
  </article>
</div>
