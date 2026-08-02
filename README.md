# A Comparative Literature Review of Efficient Text-to-Image Diffusion Models: Evolution from PixArt-α to PixArt-Σ and Sana to Sana 1.5

## Overview

This repository accompanies the literature review entitled **"A Comparative Literature Review of Efficient Text-to-Image Diffusion Models: Evolution from PixArt-α to PixArt-Σ and Sana to Sana 1.5."**

The study investigates the evolution of two prominent families of efficient text-to-image diffusion models:

* **PixArt Family**

  * PixArt-α
  * PixArt-Σ
* **Sana Family**

  * Sana
  * Sana 1.5

Rather than evaluating models through new experiments, this review synthesizes findings reported in the original publications and analyzes how each successive model improves computational efficiency and image generation capability.

---

## Objectives

The objectives of this study are:

* Review the development of efficient Diffusion Transformer (DiT)-based text-to-image models.
* Analyze the architectural evolution within the PixArt and Sana model families.
* Compare the efficiency strategies adopted by each family.
* Summarize benchmark performance reported in the literature.
* Identify the strengths, limitations, and future research directions of efficient diffusion models.

---

## Scope

This literature review focuses exclusively on the following four papers:

| Family | Model    | Year |
| ------ | -------- | ---- |
| PixArt | PixArt-α | 2024 |
| PixArt | PixArt-Σ | 2024 |
| Sana   | Sana     | 2024 |
| Sana   | Sana 1.5 | 2025 |

The review does **not** reproduce the experiments or retrain the models. All comparisons are based on results reported in the original publications.

---

## Comparison Criteria

The reviewed models are compared using several aspects reported consistently across the literature:

* Architecture
* Attention mechanism
* Text encoder
* Image autoencoder
* Number of parameters
* Native image resolution
* Training strategy
* Sampling efficiency
* Inference speed
* Benchmark performance

  * FID
  * GenEval
  * DPG-Bench
  * CLIP Score (where available)
* Strengths and limitations

---

## Key Findings

### PixArt Family

* Introduced an efficient Diffusion Transformer (DiT) training framework.
* PixArt-Σ extends PixArt-α through weak-to-strong fine-tuning rather than full retraining.
* Employs KV-token compression to accelerate high-resolution generation.
* Achieves native 4K image synthesis while maintaining a relatively small model size.

### Sana Family

* Introduces Linear Diffusion Transformer with linear attention.
* Uses a deep-compression autoencoder (32× compression) to reduce computational cost.
* Replaces T5 with Gemma as the text encoder.
* Sana 1.5 further improves scalability through:

  * model growth,
  * depth pruning,
  * inference-time scaling,
  * memory-efficient optimization.

---

## Comparative Summary

The literature indicates that the two model families pursue efficiency using different philosophies.

| PixArt Family                              | Sana Family                                             |
| ------------------------------------------ | ------------------------------------------------------- |
| Incrementally improves existing DiT models | Redesigns the architecture for computational efficiency |
| KV-token compression                       | Linear attention                                        |
| Weak-to-strong fine-tuning                 | Model growth and pruning                                |
| Focus on resolution scaling                | Focus on efficient training and inference scaling       |

At comparable parameter sizes, the Sana family generally reports higher benchmark performance and faster inference, while PixArt demonstrates that efficient models can be upgraded to higher resolutions without retraining from scratch.

---

## References

Primary papers reviewed in this literature review:

1. J. Chen *et al.*, **PixArt-α: Fast Training of Diffusion Transformer for Photorealistic Text-to-Image Synthesis**, ICLR 2024.
2. J. Chen *et al.*, **PixArt-Σ: Weak-to-Strong Training of Diffusion Transformer for 4K Text-to-Image Generation**, 2024.
3. X. Xie *et al.*, **Sana: Efficient High-Resolution Image Synthesis with Linear Diffusion Transformers**, 2024.
4. X. Xie *et al.*, **Sana 1.5: Scaling Training-Time and Inference-Time Compute in Diffusion Transformers**, 2025.

Additional background references include surveys on diffusion models, Diffusion Transformers (DiT), DPM-Solver, and Progressive Distillation.

---

## Future Work

Potential extensions of this project include:

* Experimental benchmarking under identical hardware conditions.
* Qualitative image comparison using standardized prompts.
* Quantitative evaluation using CLIP Score, FID, GenEval, and DPG-Bench.
* Comparison with newer efficient diffusion models such as FLUX, Lumina, and SD3.

---

## License

This repository is intended for educational and academic purposes only.

The original papers remain the intellectual property of their respective authors and publishers. No copyrighted PDFs are redistributed in this repository.
