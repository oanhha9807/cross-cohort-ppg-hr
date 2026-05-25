# Clinical Trust Boundaries in Wearable PPG-Based Heart Rate Monitoring

## Overview

Continuous heart rate (HR) estimation using wearable photoplethysmography (PPG) is a foundational component of modern remote healthcare systems. However, in clinically critical regimes—particularly under high motion and elevated heart rate conditions—estimation failures may lead to **irreversible physiological information loss**, raising concerns about real-world safety.

This repository accompanies our study on **clinical trust boundaries in wearable PPG-based HR monitoring**, where we systematically evaluate model robustness across physiological and biomechanical stress conditions.

---

## Key Idea

We investigate whether large-scale foundation models for PPG-based HR estimation remain reliable under **physiological boundary conditions**, where:

- High heart rate (tachycardia range)
- High motion intensity
- Stress-induced vascular changes

lead to **non-recoverable signal degradation**.

We define a **Heart Rate × Motion Risk Matrix** to quantify failure regions where model predictions become clinically unsafe.

---

## Datasets

We evaluate across three independent cohorts:

- **PPG-DaLiA** (n=15)  
  Daily living activities with mixed motion conditions.

- **BAMI-1** (n=24)  
  Controlled treadmill running and recovery protocol.

- **WESAD** (n=15)  
  Trier Social Stress Test with strong physiological stress responses.

Total: **54 participants, 29,174 analysis windows**

---

## Methods

We perform a multi-level evaluation framework:

### 1. Risk Stratification
- Heart Rate × Motion intensity quadrant analysis
- Identification of high-risk physiological zones

### 2. Model Evaluation
- Foundation models:
  - PaPaGei
  - Pulse-PPG
- Leave-One-Subject-Out cross-validation

### 3. Ablation Studies
- Accelerometer removal impact
- Motion information dependency analysis

### 4. Clinical Safety Metrics
- AAMI/ANSI EC13 compliance rate
- Missed tachycardia detection rate

---

## Key Findings

### 1. Severe degradation in high-risk zones
- Error amplification up to **9.1×**
- MAE increases from **2.1 → 19.1 BPM** (140–160 BPM, p < 0.001)

### 2. Stress-induced failure without motion
- WESAD stress condition:
  - MAE up to **32.2 BPM**
  - Driven by peripheral vasoconstriction

### 3. Foundation models are not robust to boundary conditions
- High-HR regime (>120 BPM):
  - MAE worsens from **10.92 → 12.60**
- Scaling does not resolve physiological failure modes

### 4. Clinical safety collapse
- AAMI compliance drops to **13%** in highest-risk quadrant
- Missed tachycardia rate reaches **10.4%**

---

## Core Insight

> Wearable PPG heart rate estimation failures are driven by **irreversible signal-level information loss**, which cannot be resolved by scaling data or model size alone.

This introduces the need for:

- Explicit **clinical trust boundaries**
- **Confidence-based rejection mechanisms**
- Safety-aware deployment strategies in remote monitoring systems

---

## Repository Structure
