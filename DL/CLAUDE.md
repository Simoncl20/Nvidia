# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains an NVIDIA Deep Learning Institute (DLI) workshop focused on computer vision and image classification using PyTorch. The project consists of educational Jupyter notebooks that progressively teach deep learning concepts through hands-on exercises.

## Architecture

The codebase is organized as a series of educational notebooks with the following progression:

1. **00_jupyterlab.ipynb** - Introduction to JupyterLab environment
2. **01_mnist.ipynb** - Basic neural networks for handwritten digit classification
3. **02_asl.ipynb** - Image classification for American Sign Language using dense networks
4. **03_asl_cnn.ipynb** - Convolutional Neural Networks (CNNs) for improved ASL classification
5. **04a_asl_augmentation.ipynb** - Data augmentation techniques
6. **04b_asl_predictions.ipynb** - Making predictions with trained models
7. **05a_doggy_door.ipynb** - Pre-trained models and transfer learning (VGG16 from ImageNet)
8. **05b_presidential_doggy_door.ipynb** - Advanced transfer learning and fine-tuning
9. **06_nlp.ipynb** - Introduction to Natural Language Processing
10. **07_assessment.ipynb** - Final assessment requiring 92% accuracy on fruit classification

### Key Components

- **utils.py** - Shared utility functions including:
  - `MyConvBlock` - Reusable convolutional block with BatchNorm, ReLU, Dropout, and MaxPool
  - `get_batch_accuracy` - Calculates batch-wise accuracy
  - `train` and `validate` - Training and validation loop functions

### Common Patterns

- All notebooks use PyTorch 2 with CUDA support when available
- Standard workflow: data loading → model creation → training → validation
- Custom PyTorch Dataset classes for data handling
- DataLoader with configurable batch sizes (typically 32)
- Models are compiled with `torch.compile()` for performance
- GPU memory is cleared between notebooks using IPython kernel shutdown

## Development Environment

### Dependencies
- PyTorch 2.0+ with CUDA support
- TorchVision for datasets, transforms, and pre-trained models
- Standard data science stack: pandas, matplotlib, numpy
- Jupyter environment for interactive development

### Running Notebooks
Each notebook is self-contained and should be run sequentially. Key patterns:

```python
# Standard imports across notebooks
import torch
import torch.nn as nn
from torch.utils.data import Dataset, DataLoader
from torch.optim import Adam
import torchvision.transforms.v2 as transforms

# GPU setup
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
```

### Memory Management
All notebooks end with GPU memory cleanup:
```python
import IPython
app = IPython.Application.instance()
app.kernel.do_shutdown(True)
```

## Data Structure

Notebooks expect data in specific directories:
- ASL data: `data/asl_data/sign_mnist_train.csv` and `data/asl_data/sign_mnist_valid.csv`
- Image data: `data/doggy_door_images/` for animal classification
- Fruit data: `data/fruits/train/` and `data/fruits/valid/` for assessment

## Model Architectures

### Basic Dense Network (02_asl.ipynb)
```python
nn.Sequential(
    nn.Flatten(),
    nn.Linear(784, 512),
    nn.ReLU(),
    nn.Linear(512, 512),
    nn.ReLU(),
    nn.Linear(512, n_classes)
)
```

### CNN Architecture (03_asl_cnn.ipynb)
Uses convolutional layers with BatchNorm, ReLU, Dropout, and MaxPool2D for spatial feature extraction.

### Transfer Learning (05a/05b_doggy_door.ipynb)
- Loads pre-trained VGG16 from ImageNet
- Freezes base model weights
- Adds custom classification head
- Optional fine-tuning with very low learning rates

## Training Patterns

- CrossEntropyLoss for multi-class classification
- Adam optimizer with learning rates typically 0.001 for training, 0.000001 for fine-tuning
- Batch size of 32 is standard
- Data augmentation using TorchVision transforms
- Training/validation accuracy monitoring

## Assessment Requirements

The final assessment (07_assessment.ipynb) requires:
- 92% validation accuracy on fruit classification (fresh vs rotten: apples, oranges, bananas)
- Use of transfer learning with VGG16
- Proper data augmentation
- 6-class classification output

This is an educational codebase focused on teaching computer vision concepts progressively from basic neural networks to advanced transfer learning techniques.