# Plant Disease Detection using CNN with Attention

A CNN with channel and spatial attention that classifies leaf images of tomato, potato and bell pepper into 15 classes, using the PlantVillage dataset (20,638 images).

## Results (test set)

| Model | Accuracy |
|---|---|
| VGG16 | 76.33% |
| ResNet50 | 88.85% |
| EfficientNet-B0 | 89.39% |
| MobileNetV2 | 90.77% |
| **CNN + Attention (ours)** | **98.25%** |

The baselines used frozen ImageNet weights with only the final layer retrained (10 epochs). Our model was trained from scratch (15 epochs).

![Accuracy comparison](results/accuracy_comparison.png)

## Notebooks

1. Data exploration
2. Preprocessing
3. Baseline models
4. CNN with attention
5. Evaluation

## Setup

Requires Python 3.11, PyTorch, torchvision, scikit-learn, matplotlib and seaborn.

The dataset and trained models are not included. Download PlantVillage separately and update the data path in the notebooks.

## About

Group coursework project at Blekinge Institute of Technology (BTH). My part: data preprocessing and the CNN + Attention model.
