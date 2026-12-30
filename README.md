# Saudi Government Services QA Assistant

A question-answering assistant for Saudi e-services (Absher, Nafath, Najiz, Sehhaty, Qiwa, Sakani). It compares three ways of answering with the same small language model.

Course project for Fundamentals of Artificial Intelligence (CSC 601), Master's in AI, University of Tabuk, November 2026. By Haya Albalawi and Rawabi Alatawi.

![Interface showing the three answers side by side](images/interface.png)

## What we compared

1. **Base:** Qwen2.5-0.5B-Instruct with no training
2. **Fine-tuned:** the same model trained with LoRA on 96 questions
3. **RAG:** the base model given the three most similar training examples as context

## Results on 48 test questions

| System | Judge score (1–5) | Similarity to reference (0–1) |
|---|---|---|
| Base | 1.88 | 0.537 |
| Fine-tuned (LoRA) | **1.89** | 0.609 |
| RAG | 1.72 | **0.652** |

The two measures disagree. The judge was a 1B Llama model that scored nearly everything between 1 and 2, so its gaps are too small to mean much. In the answers we read ourselves, RAG was the most accurate. Part of that comes from the dataset, because each test question has paraphrases with the same answer in the training data.

![Training loss](images/loss_curve.png)

## Run it

Open `saudi_gov_qa.ipynb` in Google Colab with a T4 GPU. The dataset is course material and is not included. The judge needs access to `meta-llama/Llama-3.2-1B-Instruct` on Hugging Face.

## Tech

Python, PyTorch, Transformers, PEFT (LoRA), sentence-transformers, Gradio
