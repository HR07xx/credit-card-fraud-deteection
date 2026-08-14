# Credit Card Fraud Detection using Autoencoders in Keras

This repository demonstrates how to detect fraudulent credit-card transactions using an autoencoder-based anomaly detection approach in Keras. The model learns the normal behavior of genuine transactions and flags entries with unusually high reconstruction error as suspicious.

The project is based on the article and methodology described in the original blog post: [Credit Card Fraud Detection using Autoencoders in Keras](https://www.curiousily.com/posts/credit-card-fraud-detection-using-autoencoders-in-keras/).

## Overview

Credit-card fraud detection is a classic anomaly detection problem because fraudulent transactions are rare and the dataset is highly imbalanced. Instead of training a classifier on a balanced labeled dataset, this approach learns the distribution of normal transactions and treats large deviations as anomalies.

This repository includes a notebook-based implementation that:

- loads the Kaggle credit-card fraud dataset
- explores and prepares the data
- trains an autoencoder on legitimate transactions
- computes reconstruction errors to detect anomalies
- evaluates the model against provided labels
- saves the trained model and TensorBoard logs

## Why Autoencoders?

Fraudulent transactions represent a very small percentage of total activity, so standard supervised learning can struggle with class imbalance. Autoencoders are useful because they learn to reconstruct normal input and highlight abnormal behavior through high reconstruction loss.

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
    G --> H[Evaluate accuracy, precision, recall, confusion matrix]
    H --> I[Save model and logs]
```

## Repository Structure

- `fraud_detection.ipynb` - main notebook with data loading, model training, and evaluation
- `model.h5` - trained Keras model checkpoint
- `logs/` - TensorBoard logs generated during training
- `LICENSE` - project license
- `README.md` - project overview and setup instructions

## Dataset

This project uses the public Kaggle credit-card fraud dataset.

The dataset contains 284,807 transactions with 492 fraud examples. The original features have been anonymized by PCA, while `Time` and `Amount` remain as raw numerical values.

### Data Preparation

The notebook expects the dataset file at:

- `data/creditcard.csv`

The dataset is not committed to the repository, so you need to download it from Kaggle and place it in the `data/` folder.

If you downloaded the dataset archive from Kaggle, extract it into the `data` folder before running the notebook.

## Requirements

The original implementation was created with older TensorFlow and Keras versions, but it can be run in a modern Python environment with compatible dependencies.

### Install Dependencies

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Quick Start

1. Clone the repository.
2. Download the Kaggle dataset and place it in `data/creditcard.csv`.
3. Create a virtual environment and install dependencies.
4. Launch Jupyter:

```bash
jupyter notebook
```

5. Open `fraud_detection.ipynb` and run the notebook cells in order.

## Training and Evaluation

The notebook follows this process:

- data loading and inspection
- train/validation splitting
- feature scaling and preprocessing
- training the autoencoder on normal transactions
- measuring reconstruction error
- setting the anomaly threshold
- evaluating model performance with detection metrics
- saving the trained model and logs

## Notes

- This project was originally built with an older TensorFlow/Keras stack, so minor compatibility updates may be needed with modern versions.
- The dataset is intentionally excluded from version control to avoid committing large files.
- You can inspect training metrics using TensorBoard:

```bash
tensorboard --logdir=logs
```

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

### Hands-On Machine Learning from Scratch

Interested in deeper understanding of machine learning algorithms? Implement them in Python from scratch:

<a href="https://leanpub.com/hmls" target="_blank">
  <img src="https://raw.githubusercontent.com/curiousily/Machine-Learning-from-Scratch/master/.github/book-cover.png" width="250">
</a>

<a href="https://leanpub.com/hmls" target="_blank">Read the book here</a>
