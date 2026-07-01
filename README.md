# Cotiviti Intern Assessment - Generative AI Research Engineer

**Submitted by:** Jenitha Patel  
**University:** University of Chicago  
**Topic:** Topic 3 - Content Management in Health Care

---

## Overview

This repository contains all four deliverables for the Cotiviti Online Assessment. The topic explores how Generative AI can automate the translation of healthcare policy documents (clinical guidelines, billing policies, payer-provider contracts) into actionable intelligence for claims-editing and payment-integrity teams.

---

## Deliverables

| File | Description |
|------|-------------|
| `Cotiviti_OA_Written_Report.docx` | 2-page research report + MLA bibliography covering the problem space, AI trends, opportunities/threats, and three strategic recommendations |
| `Cotiviti_Hackathon_POC.ipynb` | Colab-ready Jupyter notebook demonstrating four capabilities: extractive summarization, version comparison (diff), policy-to-rule conversion, and semantic search - with a Gradio UI |
| `Cotiviti_OA_Presentation.pptx` | 11-slide deck overviewing the report and POC |
| Video | Screen-share walkthrough of the slides and live notebook demo |

---

## POC - Running the Notebook

1. Open `Cotiviti_Hackathon_POC.ipynb` in [Google Colab](https://colab.research.google.com/drive/1nAqRwymTaITyODtDZMBKdM0um9KBzmTj?authuser=1#scrollTo=vz6yWoah0GQN) 
2. Run all cells (`Runtime → Run all`)
3. Try using the interactive UI.

No API keys or external services required - all capabilities use first-principles Python.

---

## Key Findings

- **94%** of health plans have adopted AI in some form, yet policy-to-rule translation remains largely manual
- Plain prompting fails on numeric/threshold rules; deterministic logic (encoded rules + RAG) is required for production use
- Three recommendations for Cotiviti: a governed policy-to-rule pipeline, a versioned RAG knowledge base, and automated policy-change monitoring
