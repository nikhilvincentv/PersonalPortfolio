---
title: "CoughSense: AI Cough & Respiratory Screening"
student_names: "Nikhil Vincent"
grade: 11
year: 2026
category: "Healthcare ML"
tags: ["audio", "whisper", "deep-learning", "react-native", "ieee-healthcom"]
summary: "A phone app and deep learning model that screens cough recordings for respiratory disease. 82.3% balanced accuracy across five classes on 18,301 recordings. Sole-author paper accepted at IEEE HealthCom 2026."
hero_image: "/images/viceversa-landing.jpeg"
gallery:
  - "/images/viceversa-landing.jpeg"
  - "/images/resume/ai-cough-1.png"
  - "/images/resume/ai-cough-2.png"
links:
  - label: "Paper (arXiv:2606.02998)"
    url: "https://arxiv.org/abs/2606.02998"
  - label: "CoughSense GitHub"
    url: "https://github.com/nikhilvincentv/Cough-Mobile-App"
  - label: "Demo Video"
    url: "https://www.youtube.com/watch?v=FJy52pClssQ"
videos:
  - title: "CoughAI: Congressional App Challenge 2025 (WA-01)"
    id: "FJy52pClssQ"
    note: "Ameer, Isa and Nikhil. Posted by co-founder Ameer Mohammad."
featured: true
order: 2
---
CoughSense lets someone cough into a phone and get a screening estimate for respiratory disease. A React Native app guides the recording, a backend sends the audio to a PyTorch model, and the app shows the result. It is a screening tool, not a diagnosis.

**Headline result:** a fine-tuned OpenAI Whisper encoder sorts coughs into **five classes** (COVID-19, bronchitis, pneumonia, asthma, healthy) with **82.3% balanced accuracy** on **18,301 recordings from four public datasets**. Balanced accuracy counts each class equally, so the rare classes matter as much as the common ones.

**Papers:** sole-author paper **accepted at IEEE HealthCom 2026**. Preprint on [arXiv (2606.02998)](https://arxiv.org/abs/2606.02998). A journal version is under review at JMIR mHealth and uHealth.

**The mistake that shaped it:** my first model scored 88.6% on its original dataset. On a second dataset it missed almost every sick patient. A simple test showed a basic model could guess which dataset a recording came from, so my model was picking up how the recordings were made instead of signs of illness. I rebuilt it around the Whisper encoder and retrained it on four datasets. The older V4 numbers are kept below for the record.

Click any section below for the full details.

<details>
<summary>Earlier prototype (V4) results</summary>

| Metric | Score |
|---|---|
| Balanced accuracy | **88.6% ± 0.9%** |
| Macro-AUC | **0.908** |
| Macro-F1 | **0.883** |
| Calibration error (ECE) | **0.07** |
| Model size | 2.74M parameters |
| CPU inference | ~128 ms |

Benchmarked on 2,046 Coswara patients: 1,389 healthy and 657 PCR-confirmed COVID-19, in 5-fold cross-validation. This was the earlier prototype. Its score came from one dataset and did not hold up on a second one, which is why the current model was rebuilt and retrained on four datasets.

</details>

<details>
<summary>How the earlier V4 model worked</summary>

CoughSense uses a **dual-branch CNN + Transformer** design:

- The cough waveform (16 kHz mono) is turned into **three mel spectrograms** at different resolutions (fine, medium, coarse) and stacked like the color channels of an image.
- A **CNN branch** (ResNet with squeeze-and-excitation) picks up short, local sound patterns.
- A **Transformer branch** (ViT-style patches with a 3-layer encoder) looks at the whole clip for longer-range structure.
- A learned **attention gate** decides how much to trust each branch for each clip.

Two training tricks target the hardest problem in cough AI, which is that models trained on one dataset fall apart on another (published work shows AUC dropping from 0.82 to 0.53 across datasets):

- **Domain-adversarial training.** A second head tries to guess which dataset a clip came from, and a gradient-reversal layer trains the main model to make that guess impossible. That pushes it toward features that are about the cough, not the recording setup.
- **Class-balanced supervised contrastive loss.** Each disease class gets its own temperature, so the rare COVID-19 class gets pushed apart from the others the hardest.

</details>

<details>
<summary>Data used by the earlier V4 model</summary>

| Dataset | Source | Healthy | COVID-19 | Bronchitis |
|---|---|---|---|---|
| Coswara | IISc Bangalore | 1,414 | 658 | |
| CoughVID | EPFL | | ~1,010 | 2,590 |

About **5,672 recordings** across 2 datasets and 3 conditions. Targeted augmentation (6× for the rare COVID-19 class, 2× for the others) brings training to about 12,000 samples.

</details>

<details>
<summary>What I learned along the way</summary>

- **Silence was hiding the signal.** Pretrained speech models expect 30-second clips, so a 2-second cough gets padded with about 90% silence. Restricting the pooling window to where the cough actually is added **5.1 points** of balanced accuracy. [Full write-up](/blog/coughsense-silence-problem).
- **Stability beats one lucky run.** Comparing YAMNet and wav2vec 2.0 embeddings across many repeated runs, wav2vec 2.0 was more stable, and targeted augmentation improved recall. [Full write-up](/blog/yamnet-vs-wav2vec-small-data).
- **The recording screen is part of the model.** Each recording step names one sound, a time window (for example, "Deep Cough, 4 to 8 seconds"), and an exact instruction. [Full write-up](/blog/coughsense-recording-screen).
- **Faster features.** I wrote a fused CUDA kernel that computes log-mel spectrograms about 3× faster than torchaudio on short clips. [Full write-up](/blog/cuda-mel-spectrogram-kernel).

</details>

<details>
<summary>Clinic testing and consent</summary>

I tested the prototype with patients at a community clinic. Every participant gave consent before recording, and I documented the consent procedure in writing. Faces are blurred in every photo I share from those sessions.

The clinic showed me things a dataset can't: phones held at different distances, background noise in a busy room, and people who have never been asked to cough on command. [What I'd change after testing](/blog/coughsense-what-id-change).

</details>

<details>
<summary>App and system architecture</summary>

```
Mobile app (React Native / Expo)
  └─► API (Express.js, HTTPS + JWT)
        ├─► ML service (Flask + PyTorch)
        ├─► Clerk (sign-in)
        └─► Upstash Redis (rate limit: 20 requests/min)
```

- Guided multi-step recording with a progress bar
- Results in real time, with a demo mode that runs without the backend
- Accounts handled by Clerk, so the app never stores passwords

</details>
