---
permalink: /
title: "Chandresh Pandey"
excerpt: "Applied ML researcher working across deep learning, NLP, computer vision, and model evaluation."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am an **Applied ML researcher** with an M.Tech by Research in Computer Science from **Delhi Technological University**. My work sits at the intersection of deep learning, NLP, computer vision, recommendation systems, and model evaluation.

Most recently, I worked as an **Applied Scientist Intern at Amazon Music**, where I developed a lyric-audio alignment model for a multi-million-track catalogue and worked on large-scale annotation and ranking improvements. I enjoy taking problems from data and modelling through evaluation and deployment, with an emphasis on measurable outcomes and reliable systems.

My research interests include sequence modelling, named entity recognition, efficient fine-tuning, learning to rank, LLM evaluation, and statistical monitoring.

## Experience

**Applied Scientist Intern - Amazon India, Amazon Music**  
*March 2026 - September 2026 · Bengaluru, India*

Worked on two applied ML initiatives:

- **SyncCorrection:** Built an end-to-end deep-learning model for lyric timestamp correction across a multi-million-track library. The system achieved 85 ms median onset error, with 97.1% of line starts within 500 ms. Added posterior calibration, boundary-aware supervision, and confidence-based safety routing; the projected ticket-volume reduction was approximately 26%.
- **FactRanker:** Developed a dual-LLM annotation pipeline to convert hundreds of thousands of items from single-label to multi-label data. Evaluated seven models and selected one with 73% evidence precision, 21 percentage points above the single-model baseline. The cleaned labels supported reward-signal and ranking-feature changes associated with 40% lower content repetition and 25% higher diversity in production.

**Data Engineer Intern - Gramrite Solutions**  
*November 2022 - September 2023*

Built a supervised classifier for a Smart IVR system to predict categories from keypad interaction data, achieving approximately 91% classification accuracy. Also supported web scraping for data collection and created visualizations to communicate findings.

## Research and selected work

- **Biomedical Named Entity Recognition:** Co-authored “A Contextual and Sequential Model for Biomedical Named Entity Recognition,” published in IHCI 2025 proceedings (Springer Lecture Notes in Computer Science, 2026).
- **Mixture-of-Experts State-Space Models:** Authored the preprint “More Experts, Worse Dynamics: Inverse Scaling and Spectral Bias in Mixture-of-Experts State-Space Models” (arXiv:2608.21840).
- **PromptSeg:** Developed a text-guided segmentation pipeline for drywall cracks and taping joints using CLIPSeg and LoRA fine-tuning. Achieved 0.468 mIoU with approximately 995K trainable parameters (0.6% of the 159M-parameter model).
- **LLM Behavioral Drift Monitor:** Built a monitoring system for Ollama, Groq, and Gemini using versioned prompts and statistical tests over response embeddings, with no labelled ground truth. Evaluated it across 1,000 simulated trials.

## Education

**M.Tech by Research, Computer Science and Engineering**  
Delhi Technological University · 2024-2026 · CGPA: 7.9/10

**B.Tech, Electronics and Communication Engineering (Intelligent Systems)**  
Uttarakhand Technical University · 2018-2022

## Beyond the work

I am interested in practical machine learning research: understanding why models behave the way they do, building evaluations that reveal their limitations, and translating promising methods into useful systems.

[Projects]({{ '/projects/' | relative_url }}) · [Publications]({{ '/publications/' | relative_url }}) · [CV]({{ '/cv/' | relative_url }}) · [GitHub](https://github.com/chandresh080) · [LinkedIn](https://www.linkedin.com/in/cheenu080/)
