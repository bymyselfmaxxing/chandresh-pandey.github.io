---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

## Chandresh Pandey

[Download CV (PDF)]({{ '/files/chandresh_pandey_cv.pdf' | relative_url }}){: .btn .btn--primary}

<iframe src="{{ '/files/chandresh_pandey_cv.pdf' | relative_url }}" title="Chandresh Pandey CV" width="100%" height="900" style="border: 1px solid #ddd; border-radius: 6px;" loading="lazy"></iframe>

<p>If the PDF does not display in your browser, <a href="{{ '/files/chandresh_pandey_cv.pdf' | relative_url }}">download the CV here</a>.</p>



**Applied ML Researcher**  
Bengaluru, India · [Email](mailto:chandreshpandey.work@gmail.com) · [+91-7248723555](tel:+917248723555)  
[LinkedIn](https://www.linkedin.com/in/cheenu080/) · [GitHub](https://github.com/chandresh080)

## Profile

Applied ML researcher with an M.Tech by Research in Computer Science and experience developing deep-learning models and data-driven algorithms at Amazon Music. Experience spans computer vision, model fine-tuning, algorithm evaluation, ranking, and statistical analysis. Published research in NLP and deep learning (Springer LNCS and arXiv).

## Work Experience

### Applied Scientist Intern - Amazon India (Amazon Music)
*March 2026 - September 2026 · Bengaluru, India*

**SyncCorrection · Speech/audio, lyric-audio alignment, deep learning**

Built an end-to-end deep-learning alignment model from scratch to correct lyric timestamps across a multi-million-track library.

- Achieved **85 ms median onset error**, with **97.1% of line starts within 500 ms**.
- Added posterior calibration, boundary-aware supervision, and confidence-based safety routing so outputs pass automated quality gates.
- Projected approximately **26% reduction in ticket volume**.

**FactRanker · Recommendation, ranking, LLM-based labelling**

Developed a dual-LLM annotation pipeline to convert hundreds of thousands of items from single-label to multi-label data.

- Evaluated seven models against evidence-based criteria and selected the best-performing model at **73% evidence precision**, **21 percentage points above** the single-model baseline.
- Reworked the ranking system's reward signal using the cleaned labels across millions of logged interactions.
- Added three ranking features associated with **40% lower content repetition** and **25% higher diversity** in production.

### Data Engineer Intern - Gramrite Solutions
*November 2022 - September 2023*

Built a supervised ML classifier for a Smart IVR system to predict categories from keypad interaction data, engineering input features and achieving approximately **91% classification accuracy**. Also worked on **web scraping** to collect and structure relevant data, and created **data visualizations** to support analysis and reporting.

## Publications

1. **C. Pandey, R. Katarya.** “A Contextual and Sequential Model for Biomedical Named Entity Recognition.” *IHCI 2025, Springer Lecture Notes in Computer Science (LNCS 16436), 2026.* [DOI: 10.1007/978-3-032-26349-0_35](https://doi.org/10.1007/978-3-032-26349-0_35)
2. **C. Pandey.** “More Experts, Worse Dynamics: Inverse Scaling and Spectral Bias in Mixture-of-Experts State-Space Models.” *arXiv preprint arXiv:2608.21840 [cs.LG], 2026.* [arXiv](https://arxiv.org/abs/2608.21840)

## Education

### M.Tech by Research, Computer Science and Engineering
*Delhi Technological University, Delhi · 2024-2026 · CGPA: 7.9/10*

### B.Tech, Electronics and Communication Engineering
*Specialization: Intelligent Systems · Uttarakhand Technical University · 2018-2022*

## Selected Projects

### Text-Guided Image Segmentation - PromptSeg
*Computer Vision · Parameter-Efficient Fine-Tuning · Python, PyTorch, OpenCV, CLIPSeg, LoRA*

Developed a text-guided segmentation pipeline for drywall cracks and taping joints using CLIPSeg, with an annotation pipeline converting COCO polygons and bounding boxes into segmentation masks. Implemented LoRA fine-tuning with BCE and Dice loss.

- Achieved **0.468 mIoU** using approximately **995K trainable parameters** (0.6% of the 159M-parameter model), compared with 0.530 mIoU from full fine-tuning.
- [Source code](https://github.com/chandresh080/promptseg)

### LLM Behavioral Drift Monitoring System
*LLM Evaluation · Statistical Monitoring · MLOps · Python, SciPy, FastAPI, MLflow, SQLite, Docker*

Built a monitoring system to detect behavioral drift across Ollama, Groq, and Gemini using versioned prompts and statistical tests on response embeddings, without labelled data.

- Evaluated detection across **1,000 simulated trials**, with a **1.9% false-positive rate**.
- Sequential alerting detected all injected shifts across 100 simulated 90-day trials, with a **0.97-day mean detection delay** and **0.18 false alarms per 100 days**.
- [Source code](https://github.com/chandresh080/llm-drift-monitor)

## Technical Skills

- **Programming and data:** Python, C++, SQL, Pandas, NumPy, EDA, feature engineering
- **Machine learning:** Statistical analysis, regression, clustering, decision trees, random forests, boosting (XGBoost, LightGBM), SVM, model evaluation, deep learning, computer vision
- **AI and deep learning:** CNNs, image segmentation, object detection, OpenCV, PyTorch, Hugging Face, LoRA
- **Tools and platforms:** Scikit-learn, Git, Linux, Docker, FastAPI, MLflow, AWS

## Achievements

- **1st Place, Amazon Music Hackathon 2026** - graph-based music discovery prototype.
- **Leadership Recognition, Amazon Music** - lyrics auto-fix demo selected as a favourite by the VP.
