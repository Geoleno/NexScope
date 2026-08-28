# NexScope 🔬

> AI-powered iOS app that screens for **tuberculosis** by detecting *Mycobacterium tuberculosis* (acid-fast bacilli) in sputum smear images using on-device computer vision.

**Role:** Tech Lead · **Context:** Apple Developer Academy @BINUS

![Swift](https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white)
![Core ML](https://img.shields.io/badge/Core%20ML-000000?style=flat&logo=apple&logoColor=white)
![Vision](https://img.shields.io/badge/Vision-000000?style=flat&logo=apple&logoColor=white)
![YOLOv11](https://img.shields.io/badge/YOLOv11%20Nano-00FFFF?style=flat)

---

## The problem

Tuberculosis diagnosis in low-resource settings often relies on manual microscopy — a slow, expertise-dependent process. NexScope explores whether an on-device model can assist screening by automatically detecting and highlighting bacilli in a sputum smear image, directly on an iPhone with no server dependency.

## What it does

- Takes a sputum smear image and runs **on-device computer-vision inference** to locate acid-fast bacilli.
- Deploys a **YOLOv11 Nano** model converted to **Core ML**, reaching **~80% detection accuracy**.
- Runs fully offline — designed for settings with limited connectivity.

## My role (Tech Lead)

- Researched the AI implementation approach and evaluated multiple model families for the detection task.
- Planned the model-training timeline and coordinated the technical direction of the team.
- Owned the model → Core ML → on-device deployment pipeline.

## Research behind it

The detection approach was developed and validated in a separate research repo before deployment:
👉 **[afb-detection-plan1](https://github.com/Geoleno/afb-detection-plan1)** — Faster R-CNN ResNet50-FPN in PyTorch, with grouped stratified 5-fold cross-validation and perceptual-hash dedup on the Uganda ZN-stained TB dataset.

## Tech stack

`Swift` · `Core ML` · `Vision` · `YOLOv11 Nano` · `iOS`

## Status & disclaimer

Prototype built for learning and demonstration. **Not a medical device** and not intended for clinical or diagnostic use.
