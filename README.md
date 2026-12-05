# Erdem Aslan

[Website](https://erdemwilkinson.github.io/) · [LinkedIn](https://www.linkedin.com/in/erdem-aslan-89a29b278/) · [Hugging Face](https://huggingface.co/inviolus)

Embedded and TinyML developer. I write ESP32 firmware in C (ESP-IDF) and train small int8 models that fit on microcontrollers. I also build web and mobile apps.

I started with Arduino in the national "Kod Adı 2023" project. These days I'm working on a Turkish OCR model, a multi-domain person detector (land, offshore sea, experimental subsea), a simulated autonomous search policy, an offline Turkish speech baseline (all three verified together on a real ESP32-P4 in 312.5 KB Flash), a local tool for cutting attention heads in language models, and a handheld multi-tool on the ESP32-C6. My READMEs say what has been measured and what hasn't.

## Main projects

**[makeshift-flipper](https://github.com/ErdemWilkinson/makeshift-flipper)**
A DIY Flipper Zero-style handheld on a single ESP32-C6. The menu and the Wi-Fi and BLE tools run on the device. RFID and IR aren't tested on hardware yet.

**[InviolusOCR](https://github.com/ErdemWilkinson/InviolusOCR)** · [Hugging Face](https://huggingface.co/inviolus/InviolusOCR)
Reads one line of printed Turkish text, in three int8 sizes: Base (598 KB) reads 77.3% of held-out lines exactly (46.5% on printed-document lines, 56.2% on real scene text); Small (298 KB) and Nano (171 KB) are pruned from it and run in 760 ms and about 420 ms per line on an ESP32-P4.

**[VoxHOD](https://github.com/ErdemWilkinson/VoxHOD)** · [Live Demo](https://huggingface.co/spaces/inviolus/voxhod-demo) · [Terra HF](https://huggingface.co/inviolus/VoxHOD) · [Offshore HF](https://huggingface.co/inviolus/VoxHOD-Offshore) · [Subsea HF (alpha)](https://huggingface.co/inviolus/VoxHOD-Subsea)
Finds people in aerial images, built and trained from scratch as full-int8 TFLite models:
- **Terra (HERIDAL):** 191 KB heat-only v4 (`FV_SOUP_V2`, **84.1%** recall at 0.3 FA, **67.7%** WiSARD; `FV_HSD` 335.7 ms/tile on ESP32-P4) and **74.7 KB nano (`TERRA_FN_KD`, 0.193 FA/tile** at 80% recall, **0.73** NOMAD 4k FA, **83.3%** at 0.3 FA, 155.1 ms/tile & 211.9 KB arena on ESP32-P4), alongside the original v3 (197 KB) and nano (75 KB).
- **Offshore v1.0 (SeaDronesSee, CC0 1.0 → Apache 2.0 weights):** `FV_SOUP_V2` (191.0 KB) reaches **0.089 FA/tile** at 80% recall (**90.7%** recall at 0.3 FA, **98.3%** on 8–16 px swimmers) across 4,512 unseen test tiles; **`OFF_PICO_KD` (`55.0 KB`, `w=0.375` SIMD-aligned)** matches `74.7 KB` Nano at **0.185 FA/tile** (`84.6%` at 0.3 FA, `72.3%` at 0.1 FA).
- **Subsea v0.1-alpha (SeaClear, experimental):** cross-site underwater baseline (16.7% recall at `t=0.20` on unseen Lokrum test).
- The non-commercial branch [VoxHOD-NC](https://github.com/ErdemWilkinson/VoxHOD-NC) is also trained on Turkish drone footage by Ferhat Tatık ([@ferhattatik_dronoloji](https://www.instagram.com/ferhattatik_dronoloji/)). Its current version (v2) finds 62.2% of the people in that footage, against 32.9% for VoxHOD.

**[VoxScout](https://github.com/ErdemWilkinson/VoxScout)** · [Hugging Face](https://huggingface.co/inviolus/VoxScout)
VoxHOD's larger sibling, for a ground station or as a second stage rather than a microcontroller. It is built on Google's EfficientNet-B0 (ImageNet weights, Apache 2.0) with VoxHOD's head, data and training code, so it is a separate project. As a 5.2 MB int8 file it raises 4 to 5 times fewer false alarms than the VoxHOD nano recipe at the same recall. Device speed is not measured yet.

**[Flâneur](https://github.com/ErdemWilkinson/Flaneur)** · [Hugging Face](https://huggingface.co/inviolus/Flaneur)
A tiny search-and-navigation policy learned from scratch in fast Numba simulations with Asymmetric Actor-Critic (0 B deploy overhead), quantized to full-int8 I/O in **60.5 KB** (`1.652 ms`, `12.0 KB` arena on a real ESP32-P4) and **21.2–21.5 KB** nano (`0.888 ms`, `10.9 KB` arena on ESP32-P4):
- **Terra 1 km:** **82.8%** full-int8 (nano **82.1%**) on unseen test seeds vs 80.6% for the best hand-written rule (3-seed val mean 81.8 ± 2.3%; all 3 seeds beat the rule on 2,000-seed McNemar).
- **Offshore (moving leeway drift, wind, sun glint):** **97.8%** full-int8 on the **21.5 KB Nano** (beating the 60.5 KB Full model at `97.5%`, 3-seed val `97.2 ± 0.4%`).
- **Subsea (3D depth layers, currents, passive hydrophone):** **97.3%** full-int8 (3-seed val 96.9 ± 0.4%, 0.03 wrong reports; nano **97.1%**).
Policy evaluation is still simulation-only (not flown on a real drone yet). Multi-drone, a success-probability head and pruning did not work and are written up as failures.

**[DictarisASR](https://github.com/ErdemWilkinson/DictarisASR)** · [Hugging Face](https://huggingface.co/inviolus/DictarisASR)
Pipeline for offline Turkish voice commands (whispered speech included) plus tiny open-vocabulary Turkish CTC baselines (formerly `turkish-asr-whisper`). **DictarisASR v2 Flagship** (`176.9 KB` full-int8 1D-Conv bottleneck CTC with `ReLU6` + 0-byte InterCTC, `stride=2`, 95k commercial-clean Turkish clips) runs in **630.5 ms per 4 s audio (6.34× real-time, 44.9 KB arena) on an ESP32-P4** and scores **28.42% FP32 / 31.03% full-int8** greedy CER on FLEURS Turkish test (**33.15% / 34.69%** Common Voice, **34.60% / 37.21%** MediaSpeech TR). Lighter tiers are also published: **v2 Slim (`137.4 KB`, 30.82% FP32 / 33.07% int8)** and **Pico (`84.7 KB` sub-100 KB Turkish ASR, 40.52% FLEURS / 45.13% CV int8)**. The whispered command dataset isn't recorded yet.

**[Neshter](https://github.com/ErdemWilkinson/neshter)**
A 100% local tool (no cloud API, no account, no telemetry) that loads Llama, Qwen2 and Gemma2 models from your own computer, shows which attention heads and behavior directions do what, measures and silences selected parts, and saves the result as a new GGUF-compatible model. Each cut is measured against 30 layer-matched random head sets; on SmolLM2-135M, cutting two heads drops the probability of "Paris" from 48% to 20%. There is an Android app that runs the model on the device.

## Other projects

- [deneysel_teknik_destek](https://github.com/ErdemWilkinson/deneysel_teknik_destek): a USB support terminal for municipal IT. An ESP32-P4 tells the PC it's plugged in, and the technician opens a repair terminal where an AI agent can only call whitelisted tools and asks before changing anything.
- [Açık Masa](https://github.com/ErdemWilkinson/Frp_deneysel): an online D&D 5e table for a DM and a player (React, Node.js). Finished.
- [evosim](https://github.com/ErdemWilkinson/evosim): an evolution simulation you can [play in the browser](https://erdemwilkinson.github.io/evosim/).
- [Shaman](https://github.com/ErdemWilkinson/Shaman): Android app that ranks possible conditions from symptoms. My graduation project.
- [beamer-pc2](https://github.com/ErdemWilkinson/beamer-pc2): my fork of [Beamer](https://github.com/kalkman-code/beamer) that sends files and apps to the other PC.

## Experience

**OME Marketing (Dubai)**, intern / contractor, 2026
Built "Onaylı Emlak", a real-estate app (Expo, Firebase, iyzico).

## Skills

- **Embedded and ML:** C (ESP-IDF), ESP32, Arduino, Python, TensorFlow / TFLite, int8 quantization
- **Software:** TypeScript, React, Node.js, React Native (Expo), PostgreSQL (Supabase), Kotlin (Jetpack Compose), Firebase

## Education

Karadeniz Technical University, Associate Degree in Computer Programming, Trabzon

Turkish (native), English (professional).

**Licenses:** code in InviolusOCR, VoxHOD, VoxScout and Flâneur is Apache 2.0 with a NOTICE file (earlier commits MIT); other repositories are MIT. Model weights keep the terms of their training data: Flâneur and VoxHOD-Offshore (SeaDronesSee CC0 1.0) are Apache 2.0, VoxHOD (Terra), VoxHOD-Subsea and VoxScout (EfficientNet-B0 Apache 2.0 backbone) are CC BY 4.0, VoxHOD-NC is CC BY-NC 4.0 and InviolusOCR is CC BY-NC-SA 4.0 (see each MODEL_LICENSE.md).

I'm open to internships, junior roles, freelance work and collaborations. The easiest way to reach me is here on GitHub, on [LinkedIn](https://www.linkedin.com/in/erdem-aslan-89a29b278/) or through my [website](https://erdemwilkinson.github.io/).
