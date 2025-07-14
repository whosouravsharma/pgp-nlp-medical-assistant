# Medical Assistant — LLM & RAG Question Answering

> PostGraduate Program in Machine Learning & Data Science — Natural Language Processing project.

## Problem

Clinicians need fast, grounded answers from a large medical reference manual. This project
builds a question-answering assistant over that manual, comparing a plain LLM, a
prompt-engineered LLM, and a Retrieval-Augmented Generation (RAG) pipeline that grounds
answers in the source document.

## Approach

- **Part 1** — Baseline question answering with an LLM
- **Part 2** — Prompt engineering to improve answer quality
- **Part 3** — Data preparation: load and chunk the medical manual
- **Part 4** — RAG pipeline: embeddings + vector retrieval + grounded generation
- **Part 5** — Evaluation across approaches
- **Part 6** — Actionable insights and recommendations

## Data

The source `medical_diagnosis_manual.pdf` (~20 MB) is **not committed** — see the course
materials for the manual. Place it under `dataset/` to run the RAG cells.

## Tech stack

Python · LangChain · Hugging Face / OpenAI · FAISS/Chroma · PyPDF

## Run

```bash
pip install langchain langchain-community pypdf sentence-transformers faiss-cpu jupyter
jupyter notebook medical_assistant_rag.ipynb
```
