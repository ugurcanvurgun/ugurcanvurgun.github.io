---
layout: single
title:  "NLP for Social Good: Insights from Gun Violence Dataset"
permalink: /NLP_SocialImpact/

---

In our recent study with [Upasana Dutta](https://upasanadutta.owlstown.net/), [Hita Kambhamettu](https://hita-k.github.io/), and [Neil Sehgal](https://sehgal-neil.github.io/), we used NLP to extract gun violence data from news articles. The study examines how well large language models can annotate large datasets with little human input. Our study builds upon the [Gun Violence Database](https://aclanthology.org/D16-1106/), a resource for NLP described by Ellie Pavlick, Heng Ji, Xiaoman Pan, and Chris Callison-Burch ([Pavlick et al., EMNLP 2016](https://aclanthology.org/D16-1106/)).

Key results include fine-tuning a relatively tiny Flan-T5 model, which improved its approximate F1 score in annotating key points in the text from 36% to 67%. Exploring GPT models, we found that GPT 3.5 Zero-Shot achieved a 66% approximate F1 score, and GPT-4 with Three-Shot prompting reached 76%. These results highlight how different prompting strategies influence the efficacy of advanced LLMs in complex information extraction.

I presented these results at the Semantica Lab's meeting at the [Institute for Biomedical Informatics](https://ibi.med.upenn.edu/), led by [Danielle L. Mowery](https://www.med.upenn.edu/apps/faculty/index.php/g275/p9165197), fostering discussions on using LLMs in annotating unstructured text in health contexts (e.g., EHR data or provider-patient interactions).

