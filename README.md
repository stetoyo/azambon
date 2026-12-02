# Alessandro Zambon

M.Sc. Biomedical Engineering (Medical Physics) at TU Delft  
[LinkedIn](https://www.linkedin.com/in/alessandro-zambon-402a8941b) · [a.zambon04@gmail.com](mailto:a.zambon04@gmail.com)

Hi, I'm Alessandro, an Italian biomedical engineering student currently living in the Netherlands for my M.Sc. in Medical Physics at **TU Delft**. Before moving to Delft, I completed my B.Sc. in Biomedical Engineering at the **University of Padua** and spent an Erasmus+ semester at **Lodz University of Technology** in Poland.

I enjoy working on problems where physical signal or image acquisition meets software and machine learning, whether that means debugging noisy ECG traces on an ESP32 on a lab bench, looking into the SNR limits of portable low-field MRI, or trying to model irregular longitudinal clinical datasets.

### Current Research

I am currently working with a research group at **TU Delft** on medical vision foundation models (`MedSAM`, ViT-B/16) for **2D cardiac MRI segmentation** in PyTorch. Our focus is on mechanistic interpretability and structured dynamic pruning: understanding how attention heads and MLP blocks specialize so large Vision Transformer encoders can be compressed without degrading thin anatomical boundaries such as the left ventricular myocardium. Code and documentation will be published once the study is completed.

### Selected Projects

- **[als-synthetic-clinical-data](https://github.com/stetoyo/als-synthetic-clinical-data)** — *B.Sc. Thesis, University of Padua.* Built and benchmarked a longitudinal synthetic data pipeline (`Synthcity`, PyTorch) on the H2020 BRAINTEASER ALS registry (2,224 patients, 18,190 visits), comparing 88 `TimeGAN` and 11 `FourierFlows` runs across statistical fidelity, `XGBoost` survival utility, and patient re-identification risk.
- **[lumencor-ecg-3d-heart](https://github.com/stetoyo/lumencor-ecg-3d-heart)** — *ESFE 2025 Project, Lodz University of Technology.* Led hardware integration and MicroPython firmware for a low-cost cardiology teaching prototype: single-lead ECG acquisition (`AD8232` + `ESP32-WROOM`), real-time R-peak detection, 4-chamber PWM LED actuation (+120 ms AV delay) inside a 3D-printed heart, and BLE telemetry.
- **[medical-imaging-mri-reviews](https://github.com/stetoyo/medical-imaging-mri-reviews)** — *TU Delft & Lodz University of Technology.* PRISMA 2020 systematic review on deep learning reconstruction and synthesis in portable low-field brain MRI (`0.047T–0.23T`), alongside a technical review on single-shot Echo Planar Imaging (`EPI`) k-space physics and artifacts.
- **[arduino-mq3-breathalyzer](https://github.com/stetoyo/arduino-mq3-breathalyzer)** — *Course Project, Lodz University of Technology.* Portable breathalyzer on Arduino Uno (C++) using an `MQ-3` gas sensor with startup clean-air calibration, non-blocking `74HC595` 4-digit display multiplexing, and PWM RGB status feedback.
- **[biomedical-engineering-reports](https://github.com/stetoyo/biomedical-engineering-reports)** — *Coursework, Lodz University of Technology.* Surface EMG (`10–500 Hz`) lab study comparing thoracic and lumbar latissimus dorsi activation across pull-up and row exercises, plus a report on prosthetic heart valves, 1st–4th generation VADs, and pediatric VAD flow validation (`PIV`).

### Background & Skills

- **Education:**
  - `2026 – present` — M.Sc. in Biomedical Engineering (Medical Physics), **TU Delft**
  - `2025 – 2026` — Erasmus+ Exchange, **Lodz University of Technology**
  - `2023 – 2026` — B.Sc. in Biomedical Engineering, **University of Padua**
- **Tools:** `Python` (`PyTorch`, `NumPy`, `Pandas`, `Matplotlib`, `XGBoost`, `Synthcity`), `MATLAB`, `C/C++` (Arduino), `MicroPython` (`ESP32`), `3D Slicer`, `Git`
- **Languages & Certifications:** Italian (native), English (**IELTS Academic 8.0 — CEFR C1**); *Machine Learning with Python* & *Scientific Computing with Python*; *Ready Teddy Go* Robotics Course
