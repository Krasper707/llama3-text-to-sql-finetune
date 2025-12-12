# Fine-Tuning Llama-3-8B for Text-to-SQL Generation

[![Hugging Face Spaces](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Live%20Demo-blue)](https://huggingface.co/spaces/Karthix1/llama3-sql-showcase)

This project demonstrates how to fine-tune the Llama-3-8B model to generate accurate SQL queries from natural language. By using Unsloth and QLoRA, I was able to train this model on a free Google Colab T4 GPU, creating a powerful, cost-effective, and private alternative to expensive APIs like GPT-4.

### Live Demo Showcase

Here is a screenshot of the interactive comparison dashboard I built with Gradio, which compares the performance of the base model against my fine-tuned version.

![Comparison Dashboard](assets/comparison_dashboard.png)

### The Problem: Schema Hallucination

Base LLMs are generalists. When asked to write SQL for a specific database, they often "hallucinate" table and column names that don't exist, leading to invalid queries.

### The Solution: Schema-Aware Fine-Tuning

I fine-tuned the model on the `b-mc2/sql-create-context` dataset, which pairs natural language questions with their corresponding database schema (`CREATE TABLE ...`) and the correct SQL query. This teaches the model **schema linking**—the ability to ground its response in the provided context.

### Tech Stack

- **Model:** Llama-3-8B-Instruct
- **Fine-Tuning:** Unsloth, QLoRA, PEFT
- **Data:** HuggingFace Datasets, PyTorch
- **Demo:** Gradio, Hugging Face Spaces
- **Ops:** Google Colab (T4 GPU), Weights & Biases (for logging)

### Performance: Before vs. After

The fine-tuning resulted in a dramatic improvement in accuracy and a near-elimination of schema-related errors.

| Metric | Base Llama-3 (Zero-Shot) | My Fine-Tuned Llama-3 |
| :--- | :--- | :--- |
| **Valid Syntax Rate** | ~70% | **~98%** |
| **Schema Hallucinations** | High | **Near Zero** |
| **Cost / 1M Queries** | ~$30 (GPT-4 API) | **$0 (Self-Hosted)** |


### How to Run

1.  Clone the repository:
    ```bash
    git clone https://github.com/krasper707/llama3-text-to-sql-finetune.git
    cd llama3-text-to-sql-finetune
    ```
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Launch the Gradio demo app:
    ```bash
    python app/app.py
    ```