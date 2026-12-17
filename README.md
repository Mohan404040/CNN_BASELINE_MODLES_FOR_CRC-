# Colorectal Histopathology Classification | CNN Baselines

<div align="center">

<a href="https://github.com/Mohan404040"><img src="https://github.com/Mohan404040.png?size=110" width="95" alt="Mohan V S GitHub profile avatar" /></a>

**Mohan V S** · AI & Robotics · Dayananda Sagar University, Bengaluru

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Inter&size=19&duration=3400&pause=1000&color=2F81F7&center=true&vCenter=true&width=730&lines=Medical%20Image%20AI;Comparative%20CNN%20Backbones)](https://git.io/typing-svg)

[GitHub](https://github.com/Mohan404040) · [LinkedIn](https://www.linkedin.com/in/mohan077/) · [Portfolio](https://mohan-v-s-aiml-portfolio.lovable.app/)

</div>

---

 ![Python](https://img.shields.io/badge/Python-Research_Toolkit-3776AB?logo=python&logoColor=white) ![Focus](https://img.shields.io/badge/Focus-AI%2FML-4C78A8)

## Overview
An experimental deep-learning study of **colorectal histopathology classification** using the Kather 2016 tissue-image dataset. This repository records baseline model experiments before extending the work to reinforcement-learning-based learning-rate control.

## Models and experiments
- DenseNet121 baseline — `DENSENET121_BASELINE.ipynb`
- EfficientNetB4 baseline — `EFFICIENTNETB4_baseline.ipynb`
- MobileNetV2 baseline — `MobileNetV2_Baseline.ipynb`
- ResNet baseline — `Resnet_Baseline.ipynb`
- Additional EfficientNet experiment — `efficientB4_modifies_version.ipynb`

The notebooks live in [the original project folder](CNN_BASELINE_MODLES_FOR_CRC-main/). Keeping that directory preserves the uploaded experiment structure.

## Workflow
`Histology tiles → preprocessing → train/validation splits → CNN training → classification evaluation`

**Dataset:** Kather 2016 colorectal histology images. These are model-comparison experiments and **not clinical diagnostic software**. See the notebooks for the precise splits, preprocessing and metrics used in each run; results should not be compared unless their evaluation settings match.

## Reproducing
Open an experiment notebook in Jupyter or Google Colab, supply the dataset at the location expected by that notebook and run its cells in order. GPU availability may improve training time.

## Research context
This baseline work informed the later [CNN + RL adaptive learning-rate research](https://github.com/Mohan404040/CNN-RL-Hybrid-Models-for-CRC--).

## Author and attribution
**Mohan V S** · B.Tech Artificial Intelligence & Robotics (2023–2027), Dayananda Sagar University.

[GitHub](https://github.com/Mohan404040) · [LinkedIn](https://www.linkedin.com/in/mohan077/) · [Portfolio](https://mohan-v-s-aiml-portfolio.lovable.app/)
