# medical-vqa-rag-experiment

A short research report on **EVLF-FM** — an explainable vision-language
foundation model for medicine — together with an **original controlled
experiment** testing whether retrieval-augmented generation (RAG) helps a
medical visual-question-answering (VQA) model.

📄 **[Full report (PDF)](EVLF-FM-report.pdf)** ·
🌐 **[Interactive version](https://celebrated-nougat-1d23dd.netlify.app/)**

## Part 1 — Model review: EVLF-FM

EVLF-FM diagnoses across **8 imaging modalities** (CT, MRI, X-ray, PET,
endoscopy, dermatoscopy, fundus, ultrasound) with a single model, using a
three-stage pipeline (global image analysis → pixel-level localization →
reinforcement learning) and chain-of-thought style reasoning for transparency.
Reported average accuracy 0.858 / F1 0.797.

## Part 2 — Original experiment: does RAG help BLIP medical VQA?

**Hypothesis.** Adding retrieved examples to the prompt *degrades* medical VQA
for the BLIP model — and random examples hurt even more, pointing to a
structural inability to use few-shot prompts rather than a relevance problem.

**Setup**

| Component | Choice |
|-----------|--------|
| Model | `BLIP-VQA-base` |
| Knowledge base | 2000 Q–A pairs (SLAKE) |
| Test set | 100 questions (VQA-RAD) |
| Retrieval | FAISS (L2), top-2 |
| Embeddings | `all-MiniLM-L6-v2` (384-d) |
| Metric | ROUGE-L · Wilcoxon for significance |

**Result**

| Condition | ROUGE-L | Δ vs baseline | Significance |
|-----------|:-------:|:-------------:|:------------:|
| BLIP baseline | 0.350 | — | — |
| + relevant RAG (k=2) | 0.105 | −0.245 | p = 2e-6 ✅ |

**Takeaway.** For BLIP-like models, RAG is counter-productive without
fine-tuning — relevance is not the bottleneck; the model cannot exploit
few-shot context as supplied.

---
© 2026 Alexandra Krupenina · report licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
