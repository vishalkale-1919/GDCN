
# GDCN – Llama 3.2 1B Fine-Tuning Experiments

## Overview

This repository contains two Google Colab notebooks demonstrating parameter-efficient fine-tuning of Meta's Llama 3.2 1B Instruct model using LoRA and QLoRA.

The experiments focus on domain-specific text classification across four categories:

- Agriculture
- Healthcare
- Government Schemes
- Sports

The objective is to evaluate how different parameter-efficient fine-tuning techniques adapt a small language model to domain classification tasks.

## Base Model

- Model: `meta-llama/Llama-3.2-1B-Instruct`
- Framework: PyTorch
- Model ecosystem: Hugging Face Transformers
- Fine-tuning framework: PEFT / Unsloth
- Task: Multi-class text classification

## Repository Structure

| Notebook | Description |
|---|---|
| `Llama32_LoRA.ipynb` | Fine-tuning Llama 3.2 1B using standard LoRA with FP16 precision. |
| `Llama32_QLoRA.ipynb` | Fine-tuning Llama 3.2 1B using QLoRA with quantized model weights. |

## Experiments

### 1. Ordinary LoRA

The first notebook implements standard Low-Rank Adaptation (LoRA).

Key concepts:
- Frozen pretrained model weights.
- Trainable low-rank adapter matrices.
- FP16 precision.
- Adapter training and evaluation.
- Model inference and performance measurement.

### 2. QLoRA

The second notebook implements Quantized Low-Rank Adaptation (QLoRA).

Key concepts:
- Quantized pretrained model weights.
- Low-rank trainable adapters.
- Reduced GPU memory requirements.
- Adapter training and evaluation.
- Model inference and performance measurement.

## Evaluation Metrics

The experiments evaluate model performance using:

- Accuracy
- Macro-F1 Score
- Precision
- Recall
- Exact Match (EM)
- Invalid Output Rate
- Training Time
- Inference Time
- GPU Memory Consumption

## Dataset

The classification task covers four domains:

1. Agriculture
2. Healthcare
3. Government Schemes
4. Sports

The dataset is organized into training, validation and testing splits.

Each example contains text, its corresponding classification label and source information.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face PEFT
- Unsloth
- BitsAndBytes
- Google Colab
- CUDA

## How to Run

1. Clone this repository.
2. Open the required notebook in Google Colab.
3. Configure the runtime and GPU.
4. Install the required dependencies.
5. Authenticate with Hugging Face if model access is required.
6. Run the notebook cells sequentially.
7. Evaluate the fine-tuned model.

## Important Notes

- Access to the base model may require accepting its Hugging Face license and access conditions.
- GPU availability and memory requirements depend on the experiment.
- Dataset files and trained adapters may need to be supplied separately.
- Check the notebook's configuration cells before running.

## Learning Objectives

This project explores:

- How LLM tokenization and embeddings work.
- How LoRA modifies model training.
- How QLoRA reduces memory requirements.
- How parameter-efficient fine-tuning works.
- How to evaluate fine-tuned language models.

---

**Project:** GDCN  
**Model:** Llama 3.2 1B Instruct  
**Focus:** LoRA and QLoRA Fine-Tuning
