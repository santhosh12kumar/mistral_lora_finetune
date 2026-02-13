**Fine-Tuning Mistral with QLoRA (ML Reasoning Model)**

This project demonstrates end-to-end fine-tuning of a large language model (Mistral-7B) using QLoRA, focused on machine learning reasoning tasks, and explores local CPU inference limitations.

**Project Overview**

* Fine-tuned Mistral-7B using QLoRA (4-bit LoRA fine-tuning)

* Trained on custom ML reasoning dataset (step-by-step explanations)

* Successfully trained and validated on GPU (Google Colab)

* Attempted local CPU inference and documented real hardware constraints

**This project reflects real-world GenAI engineering, not just tutorial code.**

**Key Technologies**

**Model:** Mistral-7B

**Fine-tuning:** QLoRA (PEFT)

**Frameworks:**
1. Hugging Face Transformers
2. PEFT
3. TRL (SFTTrainer)
4. PyTorch

**Training Environment:**
                        Google Colab (GPU)
**Inference Environment:**
                        CPU-only laptop (Intel i5, 16 GB RAM)


**What is QLoRA?**

QLoRA enables fine-tuning large models by:

Loading base model in 4-bit quantized form

Training only low-rank adapters (LoRA)

Freezing original model weights

Reducing GPU memory usage dramatically
