# LLM VRAM Calculator

A lightweight browser-based GPU VRAM estimator for LLM training and inference setups.

## Overview

This app helps estimate GPU memory allocation based on model size, precision, training mode, sequence length, and micro-batch size. It provides a visual breakdown of model weights, optimizer/gradient memory, activation/context memory, and fixed CUDA overhead.

## Features

- Adjustable model size from 1B to 70B parameters
- Precision options: 4-bit (QLoRA), 8-bit (LoRA), 16-bit (BF16 / FP16)
- Training mode selector: QLoRA/LoRA, full fine-tuning, or inference-only
- Context length slider from 512 to 32,768 tokens
- Micro-batch size slider from 1 to 32
- VRAM breakdown bars with numeric totals
- GPU compatibility guidance for common working set sizes

## How to use

1. Open `index.html` in a browser.
2. Adjust the model size slider to the desired parameter scale.
3. Choose your precision and training mode.
4. Set the context length and batch size.
5. Review the estimated VRAM total and component breakdown.

## Input controls

- **Model Size**: estimated billions of parameters.
- **Quantization / Precision**: selects memory cost assumptions for weights.
- **Training Framework**:
  - `QLoRA / LoRA`: parameter-efficient fine-tuning.
  - `Full Fine-Tuning`: full AdamW-style optimizer and gradient storage.
  - `Inference Only`: no training optimizer overhead.
- **Context Length**: sequence length in tokens.
- **Micro-Batch Size**: batch size used for training or inference.

## Calculation details

- Model weights are calculated from parameter count and precision.
- Optimizer/gradient memory varies by mode:
  - Full fine-tuning accounts for full optimizer state.
  - QLoRA/LoRA estimates trainable LoRA parameters at ~1.5% of total size.
  - Inference mode omits optimizer overhead.
- Activation memory is approximated using batch size, context length, and model size.
- A fixed 20% CUDA/framework overhead is added to the subtotal.

## Notes

- This tool is an approximation and should be used for planning rather than exact provisioning.
- Compatibility guidance is only a reference for common GPU capacities.

## Files

- `index.html` — main app and VRAM calculator logic.
