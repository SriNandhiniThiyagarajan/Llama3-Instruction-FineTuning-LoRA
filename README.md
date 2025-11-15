# Llama3-Instruction-FineTuning-LoRA
LoRA-based fine-tuning of Llama-3.2-3B for instruction following using the FineTome-100K dataset — complete training + inference notebook.

# Fine-Tuning Llama-3.2-3B for Instruction Following using LoRA

This project focuses on fine-tuning the Llama-3.2-3B model using LoRA to improve its
instruction-following capabilities. The training was performed on the
**FineTome-100K dataset**, which contains a wide range of prompt-response examples
covering reasoning, general Q&A, text editing, summarization, and conversational tasks.

The goal of the project was to efficiently adapt a large model on limited GPU resources
while improving the quality and helpfulness of generated responses.

---

## 🛠 Tech Stack
![Python](https://img.shields.io/badge/Python-3776AB)
![HuggingFace](https://img.shields.io/badge/HuggingFace-ffcc00)
![PyTorch](https://img.shields.io/badge/PyTorch-ee4c2c)
![LoRA](https://img.shields.io/badge/LoRA-FineTuning-green)
![Llama](https://img.shields.io/badge/Llama-3.2--3B-blue)

---

## 📌 Highlights of the Project
- Used **Llama-3.2-3B** as the base pretrained model
- Applied **LoRA** for parameter-efficient fine-tuning (low VRAM requirement)
- Trained on the **FineTome-100K** instruction dataset
- Used the **Hugging Face Trainer API** for supervised fine-tuning
- Generated inference samples to compare output **before vs after fine-tuning**

---

## 📂 Repository Structure
📁 Llama3-Instruction-FineTuning-LoRA
└── 📄 Llama_3_2_3B_FT.ipynb (main notebook)


---

## ▶️ How to Run
1. Open the notebook in Google Colab / Kaggle / Jupyter
2. Install required packages (shown inside the notebook)
3. Run training cells to generate LoRA-adapted weights
4. Use the inference section to test the model with custom prompts

> Note: This repo does not redistribute the dataset; it can be downloaded from Hugging Face:
> https://huggingface.co/datasets/mlabonne/FineTome-100k

---

## 🔍 About LoRA
LoRA enables fine-tuning large language models by training only low-rank adapter
layers while keeping the base model frozen. This reduces GPU memory usage and training
time without sacrificing performance.

---

## 🙋 Author
**Srinandhini**

