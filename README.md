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

## Two apps for people who do not code

The research started as notebooks and scripts. I built two Windows desktop apps on top of it, so a coach or sport scientist can go from raw recordings to a finished dataset without opening a terminal.

| Every session and athlete in one place | Marking takeoff and landing |
|---|---|
| ![Session screen with five invented athletes and their progress](images/app-session.webp) | ![Annotation screen with keyboard controls and video queue](images/app-annotate.webp) |

| Step | What the user does | What the app does |
|---|---|---|
| **1. Import** | Drops one sensor file and one video per athlete into a folder | Finds the files, matches the names and gives each athlete a fixed ID |
| **2. Fix videos** | Clicks one button | Re-encodes each video so that single frames can be reached exactly |
| **3. Annotate** | Steps through frames, presses `T` for takeoff and `L` for landing | Saves the exact moments, with half-frame marks when an event falls between two frames |
| **4. Check** | Confirms takeoff and landing on the sensor signal | Builds the reference timing for every jump and plots it |
| **5. Extract** | Picks athletes and clicks **Extract Features** | Computes the 161 features, checks their ranges and exports the table |

![Feature extraction app with session, signal and test-split settings](images/app-features.webp)

<sub>The real apps with invented athletes.</sub>

- **Stop and continue any time.** The app remembers the state of every step for every jump.
- **Instructions on the screen.** Each step explains itself and lists its keyboard shortcuts.
- **Built for honest tests.** One menu sets whole athletes or sessions aside for testing.

Only model training stays in notebooks, because it runs on Kaggle.

## What the sensor sees

A jump lasts only a moment, so the exact timing of each phase matters more than the raw signal.

| Moment | How it is found |
|---|---|
| Start | The end of the last quiet period before the athlete moves |
| Unloading | The change of slope in vertical acceleration |
| Fastest dip | The best-ranked low point of vertical velocity |
| Braking to push-off | Vertical velocity crossing zero just before takeoff |
| Takeoff and landing | The U-Net |

Two details make the signal usable. Each jump is rotated to its own direction, so it does not matter which way the athlete was facing. Slow drift is filtered out before velocity is calculated, because small sensor errors add up quickly.

## About

Built by [Nektarios Ioannou](https://github.com/Nektarios-I). Athlete recordings and measurements are not published. Source code is private; I am happy to walk through it in an interview.

© 2026 Nektarios Ioannou. All rights reserved.
