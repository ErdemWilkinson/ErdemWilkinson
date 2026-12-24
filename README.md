# Erdem Aslan

[![Website](https://img.shields.io/badge/Website-erdemwilkinson.github.io-111827?style=flat-square&logo=githubpages&logoColor=white)](https://erdemwilkinson.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Erdem_Aslan-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/erdem-aslan-89a29b278/)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-inviolus-FFD21E?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/inviolus)
![Status](https://img.shields.io/badge/Open_to-Internships_%C2%B7_Junior_%C2%B7_Collabs-16A34A?style=flat-square)

![Silicon](https://img.shields.io/badge/Silicon-ESP32--P4_%C2%B7_S3_%C2%B7_C6-E7352C?style=flat-square&logo=espressif&logoColor=white)
![TinyML](https://img.shields.io/badge/TinyML-Full--INT8_QAT_%C2%B7_TFLite_Micro-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Edge_AI_%C2%B7_Embedded_C_%C2%B7_Local_LLMs-0F766E?style=flat-square)

Embedded and TinyML developer. I write ESP32 firmware in C (ESP-IDF) and train small full-int8 models that fit on microcontrollers. I also build web and mobile apps.

I started with Arduino in the national "Kod Adı 2023" project. These days I'm working on a suite of microcontroller-scale INT8 models—shadow-aware landing-zone segmentation, multi-domain aerial person detection, autonomous search policies, Turkish OCR, and offline Turkish speech—verified on physical **ESP32-P4**, **ESP32-S3 (Octal PSRAM + OV5640)**, and **PSRAM-less ESP32-C6** boards, alongside an air-gapped LLM self-training harness, an attention-head ablation tool, and an ESP32-C6 handheld multi-tool. My READMEs say what has been measured and what hasn't.

## TinyML Suite at a Glance (Full-INT8)

| Model | Task | INT8 Size | Headline Metric | Real Silicon Benchmark |
| :--- | :--- | ---: | :--- | :--- |
| **[PerchNet](https://github.com/ErdemWilkinson/PerchNet)** | Landing-zone segmentation | 33.5–85.6 KB | v0.3 FiLM: **83.35%** TRUE / **81.56%** BLIND mIoU | ESP32-S3 + OV5640: **54.0 ms** (**18.5 FPS**, Nano v0.2) |
| **[VoxHOD](https://github.com/ErdemWilkinson/VoxHOD)** | Aerial person detection | 55.0–191.0 KB | Offshore: **0.089 FA/tile** @ 80% rec · Terra: **0.195 FA** | ESP32-S3: **150.4 ms** (**6.65 FPS**) · P4: **155.1 ms** · C6: **1.26 s** |
| **[Flâneur](https://github.com/ErdemWilkinson/Flaneur)** | Search & navigation RL | 21.2–60.5 KB | Offshore FiLM: **98.4%** (+8.8 pts vs rule) · 2×2 km: **60.7%** | ESP32-P4: **0.89 ms** (**1,125 Hz**) · S3: **0.95 ms** · C6: **4.53 ms** |
| **[InviolusOCR](https://github.com/ErdemWilkinson/InviolusOCR)** | Single-line Turkish OCR | 131–377 KB | v3-Base: **59.38%** TS-TR exact (`bad_ops=[]`, static `batch=1`) | ESP32-P4 (v1 Small/Nano): **760 ms** / **~420 ms** per line |
| **[DictarisASR](https://github.com/ErdemWilkinson/DictarisASR)** | Offline Turkish speech | 165.3–261.1 KB | v2.5 Large QAT: **26.06%** INT8 CER (FLEURS) | ESP32-P4: **6.34× RT** · S3: **2.61×–7.39× RT** · C6: **1.58× RT** |

## Main projects

### [PerchNet](https://github.com/ErdemWilkinson/PerchNet)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-inviolus%2FPerchNet-FFD21E?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/inviolus/PerchNet)
![Target](https://img.shields.io/badge/Target-ESP32--P4_%C2%B7_S3-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Size](https://img.shields.io/badge/INT8-33.5--85.6_KB-1D4ED8?style=flat-square)
![License](https://img.shields.io/badge/License-Apache_2.0-4B5563?style=flat-square)

Shadow-aware micro landing-zone segmentation (`160×160 → 40×40×3` safety map) for drones on final approach (`<= 10–15 m` AGL), exported with static `batch=1` and `esp-tflite-micro` native INT8 ops only.
- **v0.3-BlindSafe:** adds a latent self-sun estimation head, 60% `sun_meta=0` modality dropout, `RGB565` camera quantization noise, and QAT to eliminate sensor-loss collapse. `PerchNet-FiLM v0.3` (`85.6 KB`) reaches **83.35% TRUE / 81.56% BLIND mIoU** (`100.0%` 4×4 pad); `PerchNet-Nano v0.3` (`64.6 KB`) reaches **81.08% TRUE / 79.53% BLIND mIoU** (`4.69%` TRUE / `5.35%` BLIND false-safe).
- **Real silicon (`ESP32-S3 N16R8 + OV5640`):** `PerchNet-Nano v0.2` (`33.5 KB`, `170.2 KB` arena) runs in **54.04 ms (18.5 FPS)**; `PerchNet-FiLM v0.2` (`47.3 KB`, `373.6 KB` arena) runs in **176.67 ms (5.66 FPS)**. v0.3 silicon benchmarks are pending.
- **Honest status:** trained on 5,542 Mediterranean/karst aerial photos with physically ray-cast 3D obstacles/shadows and evaluated on 300 held-out synthetic-shadow scenes. Not flight-certified yet.

### [VoxHOD](https://github.com/ErdemWilkinson/VoxHOD)
[![Live Demo](https://img.shields.io/badge/Live_Demo-HF_Space-2563EB?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/spaces/inviolus/voxhod-demo)
[![Terra HF](https://img.shields.io/badge/HF-Terra-FFD21E?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/inviolus/VoxHOD)
[![Offshore HF](https://img.shields.io/badge/HF-Offshore-FFD21E?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/inviolus/VoxHOD-Offshore)
[![Subsea HF](https://img.shields.io/badge/HF-Subsea_alpha-FFD21E?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/inviolus/VoxHOD-Subsea)
![Target](https://img.shields.io/badge/Target-ESP32--P4_%C2%B7_S3_%C2%B7_C6-E7352C?style=flat-square&logo=espressif&logoColor=white)

Tiny anchor-free aerial person detector built and trained from scratch as full-int8 TFLite models (`68.7–197 KB`):
- **Terra (HERIDAL):** active champions `FV_SOUP` (`191.0 KB`, **0.195 FA/tile** at 80% recall, `81.2%` at `0.3 FA`, `0.81` NOMAD empty FA) and `FN_HSD` (`74.7 KB`, `0.225 FA/tile` at 80% recall, `80.9%` at `0.3 FA`, `63.3%` WiSARD), plus `FN_SEP` (`68.7 KB`).
- **Real silicon:** verified on **ESP32-P4** (`155.1 ms` / `6.45 FPS` Nano, `335.7 ms` / `2.98 FPS` Full), **ESP32-S3 N16R8 + OV5640** (`150.4 ms` / `6.65 FPS` `FN_SEP`, `156.5 ms` / `6.39 FPS` `FN_HSD`), and **PSRAM-less ESP32-C6** (`1.26 s` / `0.80 FPS` `FN_SEP` via XIP Flash). Not yet flight-tested on a flying drone.
- **Offshore v1.0 (SeaDronesSee, CC0 1.0 → Apache 2.0 weights):** `191 KB` model reaches **0.089 FA/tile** at 80% recall (`90.7%` at `0.3 FA`, `98.3%` on `8–16 px` swimmers) across 4,512 unseen tiles; a `55.0 KB` pico model reaches `0.185 FA/tile`.
- **Negative results & variants:** `v5` multi-domain FG-KD raised external WiSARD recall by `+9.7 pts` (`62.2% -> 71.9%`) but over-triggered on HERIDAL/NOMAD and was not promoted; `Subsea v0.1-alpha` (`16.7%` on Lokrum) is frozen. The non-commercial branch [VoxHOD-NC](https://github.com/ErdemWilkinson/VoxHOD-NC) is trained on Turkish drone footage by Ferhat Tatık ([@ferhattatik_dronoloji](https://www.instagram.com/ferhattatik_dronoloji/)) and finds `62.2%` of people in that footage vs `32.9%` for base VoxHOD.

### [Flâneur](https://github.com/ErdemWilkinson/Flaneur)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-inviolus%2FFlaneur-FFD21E?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/inviolus/Flaneur)
![Target](https://img.shields.io/badge/Target-ESP32--P4_%C2%B7_S3_%C2%B7_C6-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Size](https://img.shields.io/badge/INT8-21.2--60.5_KB-1D4ED8?style=flat-square)
![License](https://img.shields.io/badge/License-Apache_2.0-4B5563?style=flat-square)

Compact full-int8 autonomous search-and-navigation RL policies trained from scratch in Numba simulations with Asymmetric Actor-Critic and optional FiLM telemetry conditioning:
- **Offshore 1×1 km (moving leeway drift, wind, sun glint):** `Nano FiLM` (`24.9 KB`) hits **98.4%** full-int8 (**+8.8 pts** over the `89.6%` tuned rule; `97.8%` without FiLM).
- **Terra (1 km & 2×2 km):** on `2×2 km` (`2,400 s` battery, unseen seeds), the `21.5 KB` nano hits **60.7%** full-int8 (`60.5 KB` full `53.2%`) against `34.0%` for the best hand-written rule; on `1 km`, `83.2%` full / `80.7%` nano vs `80.6%` rule.
- **Subsea (3D depth layers, currents, passive hydrophone):** **97.3%** full-int8 (`60.5 KB`) and `97.1%` nano (`21.5 KB`).
- **Real silicon:** verified on **ESP32-P4** (`0.89 ms` / **1,125 Hz** Nano, `1.07 ms` / **935 Hz** FiLM), **ESP32-S3 N16R8** (`0.95 ms` / **1,053 Hz** Nano, `1.72 ms` / **581 Hz** FiLM), and **PSRAM-less ESP32-C6** (`4.53 ms` / **221 Hz** Nano, `5.38 ms` / **186 Hz** FiLM).
- **Honest limits:** policy evaluation is simulation-only (not flown on a real drone yet). Under realistic Terra GPS + VoxHOD false-alarm stress tests, Terra 1 km drops `84.4% -> 75.2%` (`p=0.074`), so RL is currently recommended for **Offshore**. Multi-drone PPO, a `P(success)` head, and structured pruning failed and are documented.

### [InviolusOCR](https://github.com/ErdemWilkinson/InviolusOCR)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-inviolus%2FInviolusOCR-FFD21E?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/inviolus/InviolusOCR)
![Target](https://img.shields.io/badge/Target-ESP32--P4_%C2%B7_S3-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Size](https://img.shields.io/badge/INT8-131--377_KB-1D4ED8?style=flat-square)
![Ops](https://img.shields.io/badge/Export-static_batch%3D1_%C2%B7_bad__ops%3D%5B%5D-0F766E?style=flat-square)

Compact full-int8 CNN-CTC recognizer for a single horizontal line of printed Turkish text (`32×256` grayscale).
- **v3-GTC:** replaces `MaxPool2D` with strided depthwise-separable convolutions to preserve Turkish diacritics (`ç, ğ, ı, İ, ö, ş, ü`), adds a training-only GTC cross-attention auxiliary head + TF-MOT QAT, and exports with **static `batch=1` (`bad_ops=[]`)**—fixing the `GATHER`/`REDUCE_PROD` crash on `esp-tflite-micro` (ESP32-S3).
- **Real scene text (`TS-TR`, 2,078 photos):** `v3-Base` (`377 KB`, **59.38%** exact / `18.76%` CER), `v3-Small` (`236 KB`, **53.22%** / `22.17%`), and `v3-Nano` (`131 KB`, **40.33%** / `29.28%`) beat v1 by `+3.2` to `+7.2` pts while shrinking flash by `21%–37%`. Published `v1-Base` (`598 KB`) remains ahead on clean scanned `Donut` lines (`46.5%` vs `41.51%`); `v1-Small` and `v1-Nano` were measured at `760 ms` and `~420 ms` per line on ESP32-P4. Not yet integrated with an on-device line cropper.

### [DictarisASR](https://github.com/ErdemWilkinson/DictarisASR)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-inviolus%2FDictarisASR-FFD21E?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/inviolus/DictarisASR)
![Target](https://img.shields.io/badge/Target-ESP32--P4_%C2%B7_S3_%C2%B7_C6-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Size](https://img.shields.io/badge/INT8_QAT-165--261_KB-1D4ED8?style=flat-square)
![License](https://img.shields.io/badge/License-Apache_2.0-4B5563?style=flat-square)

Offline Turkish speech recognition and whispered command-classification pipeline:
- **Open-vocabulary Conv1D-CTC (`v2 / v2.5`, frozen for deployment):** trained from scratch on public Turkish speech corpora and quantized with native `Conv1D -> Conv2D` QAT: `v2.5 Large QAT` (`261.1 KB`, **26.06%** INT8 CER on FLEURS, `30.05%` Common Voice, `32.29%` MediaSpeech) and `v2 Flagship c96 QAT` (`165.3 KB`, **29.75%** FLEURS). Verified faster than real time on **ESP32-P4** (`630.5 ms` / **6.34× RT** on 4 s audio), **ESP32-S3 N16R8** (`7.39× RT` c56 on 4 s; `2.61× RT` c96 QAT and `1.48× RT` Large QAT on 8 s), and **PSRAM-less ESP32-C6** (`1.58× RT` c96 QAT on 8 s). Frozen because character-level CTC without an LM still has `~70–85%` WER.
- **12-command whisper classifier (active target):** pipeline and speaker-disjoint recording protocol are ready; real whispered hardware recordings (`INMP441 / ICS-43434`) are not recorded yet (`0` samples).

### [dreamcycle](https://github.com/ErdemWilkinson/dreamcycle)
![Focus](https://img.shields.io/badge/Local_LLMs-Air--Gapped_Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Track](https://img.shields.io/badge/STaR--SFT-12%25_%E2%86%92_56%25_holdout-0F766E?style=flat-square)
![License](https://img.shields.io/badge/License-Apache_2.0-4B5563?style=flat-square)

An air-gapped Docker harness for local LLMs (`internal`, read-only filesystem, non-root, `cap_drop: ALL`) that verifies outputs deterministically and exports strict on-policy training pairs. In the Code Arena track, sampling `Qwen2.5-Coder-7B-Instruct` (Q4_K_M) on an RTX 4050 across 150 train tasks (Best-of-4, 3 s unit-test timeout) raised `pass@1` from `26.0%` to `49.3%` `pass@4` and yielded 65 verified pairs with zero synthetic rows. On 50 unseen holdout tasks (Kaggle T4, Unsloth 4-bit QLoRA), pure DPO was neutral (`6/50` to `6/50`), while STaR-SFT on the verified `chosen` solutions went from `6/50` (`12.0%`) to `28/50` (`56.0%`). Those holdout tasks are in-distribution across the same 8 algorithmic families; cross-benchmark regression (HumanEval/MBPP) isn't checked yet. Also includes a SymPy 1.14.0 symbolic math audit loop.

### [Neshter](https://github.com/ErdemWilkinson/neshter)
![Focus](https://img.shields.io/badge/Mechanistic_Interp-100%25_Offline_GGUF-6D28D9?style=flat-square)
![License](https://img.shields.io/badge/License-Apache_2.0-4B5563?style=flat-square)

A 100% local tool (no cloud API, no account, no telemetry) that loads Llama, Qwen2 and Gemma2 models from your own computer, shows which attention heads and behavior directions do what, measures and silences selected parts, and saves the result as a new GGUF-compatible model. Each cut is measured against 30 layer-matched random head sets; on SmolLM2-135M, cutting two heads drops the probability of `"Paris"` from `48%` to `20%`. Includes an Android app that runs the model on-device.

### [VoxScout](https://github.com/ErdemWilkinson/VoxScout)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-inviolus%2FVoxScout-FFD21E?style=flat-square&logo=huggingface&logoColor=000)](https://huggingface.co/inviolus/VoxScout)
![Size](https://img.shields.io/badge/INT8-5.2_MB_EfficientNet--B0-1D4ED8?style=flat-square)

VoxHOD's larger sibling, for a ground station or as a second stage rather than a microcontroller. Built on Google's EfficientNet-B0 (ImageNet weights, Apache 2.0) with VoxHOD's head, data and training code, so it is a separate project. As a `5.2 MB` int8 file it raises 4 to 5 times fewer false alarms than the VoxHOD nano recipe at the same recall. Device speed is not measured yet.

### [makeshift-flipper](https://github.com/ErdemWilkinson/makeshift-flipper)
![Target](https://img.shields.io/badge/Target-ESP32--C6-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Firmware](https://img.shields.io/badge/ESP--IDF-C-A8B9CC?style=flat-square&logo=c&logoColor=000)

A DIY Flipper Zero-style handheld on a single ESP32-C6. The OLED menu and the Wi-Fi and BLE tools run on the device. RFID and IR aren't tested on hardware yet.

## Other projects

- [deneysel_teknik_destek](https://github.com/ErdemWilkinson/deneysel_teknik_destek): a USB support terminal for municipal IT. An ESP32-P4 tells the PC it's plugged in, and the technician opens a repair terminal where an AI agent can only call whitelisted tools and asks before changing anything.
- [Açık Masa](https://github.com/ErdemWilkinson/Frp_deneysel): an online D&D 5e table for a DM and a player (React, Node.js). Finished.
- [evosim](https://github.com/ErdemWilkinson/evosim): an evolution simulation you can [play in the browser](https://erdemwilkinson.github.io/evosim/).
- [Shaman](https://github.com/ErdemWilkinson/Shaman): Android app that ranks possible conditions from symptoms. My graduation project.
- [kopru](https://github.com/ErdemWilkinson/kopru): extends a main PC's display onto a second laptop at 60 FPS (VDD + Sunshine + Moonlight) with Beamer-style edge transitions.
- [beamer-pc2](https://github.com/ErdemWilkinson/beamer-pc2): my fork of [Beamer](https://github.com/kalkman-code/beamer) that sends files and apps to the other PC.

## Experience

**OME Marketing (Dubai)**, intern / contractor, 2026
Built "Onaylı Emlak", a real-estate app (Expo, Firebase, iyzico).

## Skills

**Embedded & TinyML**
![C](https://img.shields.io/badge/C_%28ESP--IDF%29-A8B9CC?style=flat-square&logo=c&logoColor=000)
![ESP32](https://img.shields.io/badge/ESP32--P4%2FS3%2FC6-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow_%2F_TFLite_Micro-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![INT8](https://img.shields.io/badge/INT8_QAT-0F766E?style=flat-square)

**Software & Mobile**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=000)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Expo](https://img.shields.io/badge/React_Native_%28Expo%29-000020?style=flat-square&logo=expo&logoColor=white)
![Supabase](https://img.shields.io/badge/PostgreSQL_%28Supabase%29-3ECF8E?style=flat-square&logo=supabase&logoColor=000)
![Kotlin](https://img.shields.io/badge/Kotlin_%28Jetpack_Compose%29-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=000)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

## Education

Karadeniz Technical University, Associate Degree in Computer Programming, Trabzon

Turkish (native), English (professional).

**Licenses:** code in all AI repositories (`PerchNet`, `VoxHOD`, `VoxHOD-NC`, `VoxScout`, `Flâneur`, `InviolusOCR`, `DictarisASR`, `dreamcycle`, `Neshter`) is **Apache 2.0** (with `NOTICE` files; earlier commits MIT); other repositories are MIT. Model weights keep the terms of their training data: `PerchNet`, `Flâneur` and `VoxHOD-Offshore` (SeaDronesSee CC0 1.0) are Apache 2.0, `VoxHOD` (Terra), `VoxHOD-Subsea` and `VoxScout` (EfficientNet-B0 Apache 2.0 backbone) are CC BY 4.0, `VoxHOD-NC` is CC BY-NC 4.0 and `InviolusOCR` is CC BY-NC-SA 4.0 (see each `MODEL_LICENSE.md`).

I'm open to internships, junior roles, freelance work and collaborations. The easiest way to reach me is here on GitHub, on [LinkedIn](https://www.linkedin.com/in/erdem-aslan-89a29b278/) or through my [website](https://erdemwilkinson.github.io/).
