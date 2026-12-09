# Green Arabica Coffee Bean Classification with Transfer Learning

Classifying green (unroasted) Arabica coffee beans into four quality classes (**premium, defect, peaberry, longberry**) using transfer learning, with a web demo for trying the model.

> **Status:** 🚧 In progress — planning and data exploration

## Overview

Coffee bean sorting is still largely done by hand. It is slow, error-prone due to fatigue, and inconsistent between sorters. This project explores how well image-based deep learning can automate the classification of green coffee beans, and, just as importantly, *why* the model makes the decisions it does.

### Classes

| Class     | Description                                                      |
| --------- | ---------------------------------------------------------------- |
| premium   | Normal, good-quality bean                                        |
| defect    | Defective bean (broken, insect-damaged, moldy, etc.)             |
| peaberry  | Single, rounded bean (only one seed developed inside the cherry) |
| longberry | Elongated bean                                                   |

## Dataset

This project uses the **USK-Coffee** dataset by Universitas Syiah Kuala:

- 8,000 images of green Arabica coffee beans, 4 balanced classes
- Per class: 1,200 train / 400 validation / 400 test
- License: **CC BY-NC-SA 4.0** (non-commercial use, attribution required)

The dataset is **not included** in this repository. Download it from [Roboflow Universe](https://universe.roboflow.com/norak/usk-coffe-qiph1) (classification / folder-per-class format) and place it in the `data/` folder.

**Citation:**
> A. Febriana, K. Muchtar, R. Dawood, and C.-Y. Lin, "USK-COFFEE Dataset: A Multi-class Green Arabica Coffee Bean Dataset for Deep Learning," *2022 IEEE International Conference on Cybernetics and Computational Intelligence (CyberneticsCom)*, 2022, pp. 469–473. doi: [10.1109/CyberneticsCom55287.2022.9865489](https://doi.org/10.1109/CyberneticsCom55287.2022.9865489)

## Approach

1. **Exploratory data analysis:** class balance, image properties, visual inspection, duplicate checks across splits.
2. **Baseline:** MobileNetV3 with frozen ImageNet weights (feature extraction).
3. **Controlled experiments:** compare architectures (MobileNetV3, EfficientNet, ResNet50), feature extraction vs fine-tuning, and data augmentation, changing one factor at a time.
4. **Evaluation:** accuracy, per-class precision / recall / F1 (with emphasis on recall for the *defect* class), and confusion matrices.
5. **Explainability & error analysis:** Grad-CAM to check what the model attends to, plus a review of misclassified images.
6. **Real-world test:** evaluate on my own smartphone photos of green coffee beans to measure domain shift.
7. **Deployment:** web demo (Gradio first, then FastAPI + React).

For reference, prior work reports around **84.75% accuracy** on USK-Coffee using a Swin Transformer.

## Roadmap

- [ ] **V1:** EDA, baseline, architecture comparison, error analysis, Grad-CAM, Gradio demo
- [ ] **V2:** Real-world photo evaluation (domain shift), FastAPI + React demo
- [ ] **V3:** Multi-bean detection in a single image (YOLO) and defect percentage estimation

## Tech Stack

Python · TensorFlow / Keras · scikit-learn · Gradio · FastAPI · React · Docker

## License

- Code and documentation: [MIT License](LICENSE)
- USK-Coffee dataset: CC BY-NC-SA 4.0, owned by its authors (not included in this repository)
