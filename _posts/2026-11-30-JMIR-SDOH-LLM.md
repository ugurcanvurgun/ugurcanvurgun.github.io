---
layout: single
title: "JMIR Medical Informatics, 2026: Extraction of Social Determinants of Health with LLMs"
permalink: /JMIR2026-SDOH-LLM/
---

How much can clinical notes tell us about a patient's social needs? And what do they leave out?

Our new paper in *JMIR Medical Informatics* examines both questions. I am a co-first author with Anran Huang.

We developed an LLM-based method to extract five social determinants of health from clinical notes. These were employment, financial toxicity, distress, food insecurity, and physical activity. We then compared information documented by clinicians with patients' questionnaire responses.

## From individual notes to patient records

The dataset included 1,151 notes from 97 patients across three cardio-oncology cohorts at Penn Medicine. We evaluated five models during development and selected GPT-4.1 for validation.

Across the validation batches, mean accuracy was **94% for individual notes** and **88% for patient-level classifications**. Both were measured against human annotations of clinical documentation. Most errors involved incorrect interpretation of the available evidence.

The drop in accuracy matters. Information about one patient can be spread across many encounters. Reading each note accurately does not guarantee an accurate classification across the patient's record.

## What the notes did not capture

Patients often reported financial toxicity and food insecurity that were absent from their notes. Agreement between clinician documentation and patient reports varied across the five domains. It ranged from 59% to 78%.

This gap matters for how we evaluate these tools. A model can closely match a clinical record while still missing needs that a patient reports directly. Extraction accuracy is only part of the picture. The information available in the record matters too.

The study included patients from one health system. Some categories had few positive examples. Further validation is needed across institutions and patient populations.

## Publication

**Title:** Extraction of Social Determinants of Health From Patient-Reported and Clinician-Documented Measures Using Large Language Models: Algorithm Development and Validation

**Authors:** Anran Huang, **Ugurcan Vurgun**, Anthony Thompson, Patty Kuo, Maxwell Ye, Ashley Batugo, Amanda M Smith, Congying Xia, Danielle Mowery, Bonnie Ky

**Journal:** *JMIR Medical Informatics*. 2026;14:e99147. Published November 30, 2026.

[Read the paper](https://medinform.jmir.org/2026/1/e99147) · [Project repository](https://github.com/ugurcanvurgun/sdoh-llm-clinical-notes) · [DOI: 10.2196/99147](https://doi.org/10.2196/99147)
