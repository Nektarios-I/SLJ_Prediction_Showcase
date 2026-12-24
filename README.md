<div align="center">

# Standing Long Jump Prediction

**Estimates how far an athlete jumped from one body-worn motion sensor.**

<img alt="Python: 3.10+" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white">
<img alt="U-Net: event timing" src="https://img.shields.io/badge/U--Net-event%20timing-8250df?style=flat-square">
<img alt="scikit-learn: regression" src="https://img.shields.io/badge/scikit--learn-regression-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
<img alt="source: private" src="https://img.shields.io/badge/source-private-59636e?style=flat-square">

[How it works](#how-it-works) · [Data](#data-and-evaluation) · [Tools](#tools) · [Full-quality demo](https://github.com/Nektarios-I/SLJ_Prediction_Showcase/blob/main/images/demo.mp4)

</div>

[![The dashboard detects a jump, marks its phases, computes features and predicts the length](images/demo.gif)](https://github.com/Nektarios-I/SLJ_Prediction_Showcase/blob/main/images/demo.mp4)

<sub>A real jump, processed step by step: predicted 2.10 m, measured 2.19 m. One example, not a measure of accuracy. The athlete is blurred for privacy.</sub>

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/architecture-dark.svg">
  <img alt="A sensor signal is cleaned, a U-Net finds takeoff and landing, 161 features are computed and a regressor predicts the length. Annotated video is used for training." src="images/architecture-light.svg" width="100%">
</picture>

1. **Clean the signal.** Resample from 60 to 360 Hz, remove drift, and rotate the axes to the direction of the jump.
2. **Find the moments that matter.** A U-Net marks takeoff and landing. The start, unloading and braking events come from the signal itself.
3. **Describe the jump.** 161 features cover velocity, power, impulse, depth, angles and flight.
4. **Predict the length.** A regression model turns the features into metres.

The U-Net is trained first because the regressor learns from the U-Net's own timings, so training matches real use.

## Data and evaluation

| Athletes | Jumps | Jump lengths | Features per jump |
|:---:|:---:|:---:|:---:|
| 51 | 164 | 1.17 to 2.60 m | 161 |

The models are tested only on athletes they have never seen, two at a time over 26 folds. I will publish an overall error here once the final evaluation is saved.

## Tools

| Event timing: model against manual labels | Ground truth: phases of one jump |
|---|---|
| ![Predicted probability and signals for one recording](images/unet-evaluation.png) | ![Acceleration, velocity and jerk for one jump](images/ground-truth.png) |

Two desktop apps cover the whole workflow, from importing recordings and marking video frames to exporting the feature table. A parity test compares the app's features with the research notebook's.

## About

Built by [Nektarios Ioannou](https://github.com/Nektarios-I). Athlete recordings and measurements are not published. Source code is private; I am happy to walk through it in an interview.

© 2026 Nektarios Ioannou. All rights reserved.
