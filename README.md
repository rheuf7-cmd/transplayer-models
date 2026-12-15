# TransPlayer On-Device Models (`AGY-Gemma3-v9-Champion`)

> **Gemma is provided under and subject to the Gemma Terms of Use found at [ai.google.dev/gemma/terms](https://ai.google.dev/gemma/terms).**

This repository hosts optional, on-demand GGUF translation model downloads for **TransPlayer (일본어 영상 통역)** by **Rheuf Studio**. The model is **not** bundled inside the Android APK; users may choose to download it inside the app.

## Included Release (`v9-champion`)

| Field | Value |
| :--- | :--- |
| File | `AGY-Gemma3-v9-Champion-24K-IQ4_XS.gguf` |
| Size | `417,682,048 bytes` (~398.3 MiB / 418 MB) |
| SHA-256 | `52C3DF49A6F305B3403E45FD39FD4E35A7B7AA4B790BF536E6ACFC5FA18929F1` |
| Base Model | Google Gemma 3 1B (`google/gemma-3-1b-it`) |
| Architecture | Pruned 24K JA/KO/EN vocabulary (`726M` params), `IQ4_XS` GGUF |

## Prominent Notice of Modifications (Gemma Terms §3.1)

This release is a **Model Derivative** modified from Google's Gemma 3 1B model:
1. **Vocabulary Pruning**: Reduced vocabulary to 24K Japanese/Korean/English subtitle tokens (~726M parameters) to run smoothly on mobile CPUs (`llama.cpp`).
2. **Domain Fine-Tuning**: Trained with LoRA SFT, checkpoint soup, and on-policy DPO/RPO specifically for spoken Japanese → Korean subtitle translation.
3. **Quantization**: Converted to GGUF and quantized to `IQ4_XS` using importance matrix (`imatrix`) calibration.

## License, Terms of Use & Use Restrictions

* **Notice File**: [`NOTICE`](./NOTICE)
* **Gemma Terms of Use**: [`GEMMA_TERMS_OF_USE.txt`](./GEMMA_TERMS_OF_USE.txt) ([official link](https://ai.google.dev/gemma/terms))
* **Gemma Prohibited Use Policy**: [`GEMMA_PROHIBITED_USE_POLICY.txt`](./GEMMA_PROHIBITED_USE_POLICY.txt) ([official link](https://ai.google.dev/gemma/prohibited_use_policy))

Use and redistribution of this Model Derivative must comply with the **Gemma Terms of Use** (including Section 3.1 distribution requirements and Section 3.2 use restrictions) and the **Gemma Prohibited Use Policy**.
