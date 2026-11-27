---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

## Selected Projects

### Text-Guided Image Segmentation - PromptSeg
*Computer Vision · Parameter-Efficient Fine-Tuning · Python, PyTorch, OpenCV, CLIPSeg, LoRA*

Developed a text-guided segmentation pipeline for drywall cracks and taping joints using CLIPSeg. Built an annotation pipeline to convert COCO polygons and bounding boxes into segmentation masks, then fine-tuned using LoRA with BCE and Dice losses.

- **0.468 mIoU** with approximately 995K trainable parameters, 0.6% of the 159M-parameter model.
- Full fine-tuning reference: **0.530 mIoU**.

[Source code](https://github.com/chandresh080/promptseg)

![PromptSeg qualitative results showing the original image, ground-truth mask, and model prediction]({{ '/images/projects/promptseg-qualitative.jpg' | relative_url }})


### LLM Behavioral Drift Monitoring System
*LLM Evaluation · Statistical Monitoring · MLOps · Python, SciPy, FastAPI, MLflow, SQLite, Docker*

Built a monitoring system to detect behavioral drift across Ollama, Groq, and Gemini using versioned prompts and statistical tests over response embeddings, without labelled data.

- Evaluated detection across **1,000 simulated trials**, with a **1.9% false-positive rate**.
- In 100 simulated 90-day trials, sequential alerting detected all injected shifts with a **0.97-day mean detection delay** and **0.18 false alarms per 100 days**.

[Source code](https://github.com/chandresh080/llm-drift-monitor)

![LLM Behavioral Drift Monitor dashboard showing live monitoring status and detector results]({{ '/images/projects/llm-drift-monitor-dashboard.jpg' | relative_url }})


### Off-Policy Evaluation on the Open Bandit Dataset
*Recommender Systems · Causal Evaluation · NumPy, MLflow, pytest, Docker*

Implemented inverse-propensity weighting (IPW), self-normalized IPW (SNIPW), direct method (DM), and doubly robust (DR) estimators. Benchmarked estimator behaviour across synthetic configurations with varying policy overlap and model misspecification, and evaluated on the Open Bandit Dataset using an on-policy reference.

Built a reproducible workflow with experiment tracking, tests, CI, and containerization.

[Source code](https://github.com/chandresh-pandey-ml)
