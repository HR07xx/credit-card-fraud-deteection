# Credit Card Fraud Detection using Autoencoders in Keras

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue" alt="Python 3.9+" />
  <img src="https://img.shields.io/badge/TensorFlow-Keras-FF6F00" alt="TensorFlow + Keras" />
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License" />
  <img src="https://img.shields.io/github/stars/HR07xx/credit-card-fraud-deteection?style=flat-square" alt="GitHub Stars" />
  <img src="https://img.shields.io/github/license/HR07xx/credit-card-fraud-deteection?style=flat-square" alt="License" />
</p>

This repository demonstrates how to detect fraudulent credit-card transactions using an autoencoder-based anomaly detection approach in Keras. The model learns the patterns of legitimate transactions and flags unusually high reconstruction errors as suspicious activity.

The implementation follows the methodology described in the original blog post: [Credit Card Fraud Detection using Autoencoders in Keras](https://www.curiousily.com/posts/credit-card-fraud-detection-using-autoencoders-in-keras/).

## Table of Contents

- [Overview](#overview)
- [Why Autoencoders?](#why-autoencoders)
- [Architecture](#architecture)
- [Workflow Overview](#workflow-overview)
- [Repository Structure](#repository-structure)
- [Dataset](#dataset)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Training and Evaluation](#training-and-evaluation)
- [Results](#results)
- [Notes](#notes)
- [License](#license)
- [Reference Book](#reference-book)

## Overview

Credit-card fraud detection is a classic anomaly detection problem because fraudulent transactions are rare and the dataset is highly imbalanced. Instead of training a standard classifier on a skewed dataset, this project trains an autoencoder to learn what normal transactions look like and then identifies outliers by measuring reconstruction error.

This notebook-based project includes:

- loading the Kaggle credit-card fraud dataset
- exploring class imbalance and feature distributions
- preprocessing and standardization
- training an autoencoder on normal transactions
- computing reconstruction error for anomaly detection
- evaluating the classifier-like detection results using labeled data
- saving trained model artifacts and logs

## Why Autoencoders?

Fraudulent transactions represent a tiny fraction of total card activity. That makes supervised learning difficult because the model can easily learn to favor the majority class. Autoencoders are well-suited for this because they learn to reconstruct normal inputs; abnormal transactions tend to produce much larger errors and are therefore easier to flag.

## Architecture

```mermaid
flowchart TD
    A[Transaction vector] --> B[Encoder]
    B --> C[Latent bottleneck]
    C --> D[Decoder]
    D --> E[Reconstructed transaction]
    A --> F[Reconstruction error]
    E --> F
    F --> G{Error > threshold?}
    G -->|No| H[Normal transaction]
    G -->|Yes| I[Potential fraud alert]
```

## Workflow Overview

Fraudulent transactions represent a tiny fraction of total card activity. That makes supervised learning difficult because the model can easily learn to favor the majority class. Autoencoders are well-suited for this because they learn to reconstruct normal inputs; abnormal transactions tend to produce much larger errors and are therefore easier to flag.

## Workflow Overview

```mermaid
flowchart LR
    A[Credit-card transaction data] --> B[Data cleaning and preprocessing]
    B --> C[Normalize Amount and Time features]
    C --> D[Train autoencoder on legitimate transactions]
    D --> E[Compute reconstruction error]
    E --> F{Error above threshold?}
    F -->|No| G[Normal transaction]
    F -->|Yes| H[Flag as suspicious / potential fraud]
    H --> I[Review and investigate transaction]
```

```mermaid
flowchart TD
    A[Load dataset] --> B[Explore class distribution]
    B --> C[Prepare features and scaling]
    C --> D[Split data into train and validation sets]
    D --> E[Train autoencoder]
    E --> F[Measure reconstruction loss]
    F --> G[Choose anomaly threshold]
    G --> H[Evaluate precision, recall, and confusion matrix]
    H --> I[Save model and logs]
```

## Repository Structure

```text
.
├── README.md
├── LICENSE
├── requirements.txt
├── fraud_detection.ipynb
├── model.h5
├── logs/
└── data/
    └── creditcard.csv   # downloaded from Kaggle
```

## Dataset

This project uses the public Kaggle credit-card fraud dataset.

It contains 284,807 transactions, including 492 fraud cases. The features have been anonymized using PCA, while `Time` and `Amount` remain as raw values.

### Data Preparation

Place the Kaggle dataset in the repository as:

- `data/creditcard.csv`

The dataset is intentionally not included in version control because it is large and should be downloaded separately from Kaggle.

## Installation

The original implementation was built with older TensorFlow and Keras versions, but it can still run in a modern environment with compatible dependencies.

### 1. Clone the Repository

```bash
git clone https://github.com/HR07xx/credit-card-fraud-deteection.git
cd credit-card-fraud-deteection
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## Quick Start

1. Download the Kaggle dataset and save it as `data/creditcard.csv`.
2. Activate the virtual environment.
3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `fraud_detection.ipynb` and run the cells in order.

## Training and Evaluation

The notebook performs the following steps:

- data loading and inspection
- feature scaling and preprocessing
- train/validation split
- autoencoder training on normal transactions
- reconstruction loss calculation
- anomaly threshold selection
- model evaluation using fraud labels
- saving the trained model and TensorBoard logs

You can view the training logs with TensorBoard:

```bash
tensorboard --logdir=logs
```

## Results

After running the notebook, you can evaluate the trained autoencoder with a reconstruction-error threshold and summarize the final fraud-detection metrics.

> Replace the example values below with the actual metrics from your local training run.

| Metric | Typical interpretation | Example placeholder |
| --- | --- | --- |
| Training loss | Reconstruction error on normal transactions | ~0.001 - 0.01 |
| Validation loss | Generalization quality | ~0.002 - 0.02 |
| Threshold | Error cutoff used for flagging anomalies | selected from validation distribution |
| Precision | Share of flagged cases that are truly fraudulent | update after evaluation |
| Recall | Fraction of actual frauds successfully detected | update after evaluation |
| F1 score | Balance between precision and recall | update after evaluation |

The notebook typically shows a clear separation between normal and anomalous transactions once the threshold is chosen. The final result is a fraud detector that prioritizes unusual reconstruction error rather than using a fully supervised model on a highly imbalanced dataset.

## Notes

- This project was originally developed with an older TensorFlow/Keras stack, so minor compatibility adjustments may be required depending on the installed versions.
- The dataset is intentionally excluded from version control to avoid committing large files.
- The model file `model.h5` is included as a sample checkpoint, but retraining is recommended for your own environment.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Reference Book

Interested in learning the fundamentals of machine learning by implementing algorithms from scratch?

<a href="https://leanpub.com/hmls" target="_blank">
  <img src="https://raw.githubusercontent.com/curiousily/Machine-Learning-from-Scratch/master/.github/book-cover.png" width="250" alt="Hands-On Machine Learning from Scratch" />
</a>

<a href="https://leanpub.com/hmls" target="_blank">Read the book here</a>
