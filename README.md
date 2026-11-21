# Erdem Aslan

[Website](https://erdemwilkinson.github.io/) · [LinkedIn](https://www.linkedin.com/in/erdem-aslan-89a29b278/) · [Hugging Face](https://huggingface.co/inviolus)

Embedded and TinyML developer. I write ESP32 firmware in C (ESP-IDF) and train small int8 models that fit on microcontrollers. I also build web and mobile apps.

I started with Arduino in the national "Kod Adı 2023" project. These days I'm working on a Turkish OCR model, a person detector and a search policy for search-and-rescue drones, a local tool for cutting attention heads in language models, and a handheld multi-tool on the ESP32-C6. My READMEs say what has been measured and what hasn't.

## Main projects

**[makeshift-flipper](https://github.com/ErdemWilkinson/makeshift-flipper)**
A DIY Flipper Zero-style handheld on a single ESP32-C6. The menu and the Wi-Fi and BLE tools run on the device. RFID and IR aren't tested on hardware yet.

**[InviolusOCR](https://github.com/ErdemWilkinson/InviolusOCR)** · [Hugging Face](https://huggingface.co/inviolus/InviolusOCR)
Reads one line of printed Turkish text, in three int8 sizes: Base (598 KB) reads 77.3% of held-out lines exactly (46.5% on printed-document lines, 56.2% on real scene text); Small (298 KB) and Nano (171 KB) are pruned from it and run in 760 ms and about 420 ms per line on an ESP32-P4.

**[VoxHOD](https://github.com/ErdemWilkinson/VoxHOD)** · [Hugging Face](https://huggingface.co/inviolus/VoxHOD)
Finds people in drone images, built and trained from scratch: 197 KB as int8 (v3), or 75 KB for the nano variant. v3 finds 83.9% of the people in the HERIDAL test set and runs in 321 ms per tile on an ESP32-P4 (nano 151 ms). The non-commercial branch [VoxHOD-NC](https://github.com/ErdemWilkinson/VoxHOD-NC) is also trained on Turkish drone footage by Ferhat Tatık ([@ferhattatik_dronoloji](https://www.instagram.com/ferhattatik_dronoloji/)). Its current version (v2) finds 62.2% of the people in that footage, against 32.9% for VoxHOD.

**[VoxScout](https://github.com/ErdemWilkinson/VoxScout)** · [Hugging Face](https://huggingface.co/inviolus/VoxScout)
VoxHOD's larger sibling, for a ground station or as a second stage rather than a microcontroller. It is built on Google's EfficientNet-B0 (ImageNet weights, Apache 2.0) with VoxHOD's head, data and training code, so it is a separate project. As a 5.2 MB int8 file it raises 4 to 5 times fewer false alarms than the VoxHOD nano recipe at the same recall. Device speed is not measured yet.

**[Posibrain](https://github.com/ErdemWilkinson/Posibrain)** · [Hugging Face](https://huggingface.co/inviolus/Posibrain)
A search policy for a rescue drone, learned from scratch in a fast simulation: a small CNN trained with PPO that searches a 1 km forest map without knowing where the person is. It is 60.8 KB as int8 (a half-width variant is 21.8 KB) and finds the person in 83.2% of held-out simulated episodes, against 80.6% for the best hand-written rule, so "slightly better than a tuned rule". Everything is simulation; nothing ran on a drone or a microcontroller. Multi-drone, a success-probability head and pruning did not work and are written up as failures.

**[Neshter](https://github.com/ErdemWilkinson/neshter)**
A 100% local tool (no cloud API, no account, no telemetry) that loads Llama, Qwen2 and Gemma2 models from your own computer, shows which attention heads and behavior directions do what, measures and silences selected parts, and saves the result as a new GGUF-compatible model. Each cut is measured against 30 layer-matched random head sets; on SmolLM2-135M, cutting two heads drops the probability of "Paris" from 48% to 20%. There is an Android app that runs the model on the device.

## Other projects

- [turkish-asr-whisper](https://github.com/ErdemWilkinson/turkish-asr-whisper): pipeline for offline Turkish voice commands, whispered speech included. The command dataset isn't recorded yet; a small Turkish speech-recognition research baseline is on [Hugging Face](https://huggingface.co/inviolus/erdem-asr-tr-baseline).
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

Turkish (native), English (professional). Outside of code I play Space Station 13.

**Licenses:** code in InviolusOCR, VoxHOD and VoxScout is Apache 2.0 with a NOTICE file (earlier commits MIT); other repositories are MIT. Model weights keep the terms of their training data: VoxHOD is CC BY 4.0, VoxScout is CC BY 4.0 (its backbone is Google's EfficientNet-B0, Apache 2.0), VoxHOD-NC is CC BY-NC 4.0 and InviolusOCR is CC BY-NC-SA 4.0 (see each MODEL_LICENSE.md).

I'm open to internships, junior roles, freelance work and collaborations. The easiest way to reach me is here on GitHub, on [LinkedIn](https://www.linkedin.com/in/erdem-aslan-89a29b278/) or through my [website](https://erdemwilkinson.github.io/).
