# CNN Hybrid Phishing Detection

A deep learning approach for phishing website detection using a 3-channel CNN architecture that analyzes URL patterns, HTML content, and structural features.

## Overview

This project implements a Convolutional Neural Network (CNN) model with multi-input architecture for detecting phishing websites. The model processes three types of inputs:
1. **URL Channel** - Analyzes URL patterns and characteristics
2. **HTML Text Channel** - Processes cleaned HTML content
3. **Structural Features Channel** - Extracts 10 HTML structural indicators

### Key Features

- 3-channel CNN architecture with intermediate fusion
- BatchNormalization for improved training stability
- L2 regularization and dropout for overfitting prevention
- Automated structural feature extraction from HTML
- Support for hyperparameter tuning via Keras Tuner

## Model Architecture

```
Input Channels:
├── URL Channel (Conv1D → BatchNorm → MaxPool → Dropout) × 3
├── HTML Text Channel (Conv1D → BatchNorm → MaxPool → Dropout) × 3
└── Structural Features (Dense → Dropout)

Fusion Layer: Concatenate all channels

Classification:
├── Dense (512) + L2 Reg + Dropout
├── Dense (256) + L2 Reg + Dropout
├── Dense (128) + L2 Reg + Dropout
└── Output (Sigmoid)
```

### Structural Features Extracted

| Feature | Description |
|---------|-------------|
| `num_forms` | Number of form elements |
| `num_inputs` | Number of input fields |
| `num_password_fields` | Password input fields |
| `num_links` | Number of anchor tags |
| `num_external_links` | External href links |
| `num_images` | Number of image elements |
| `num_scripts` | Number of script tags |
| `num_iframes` | Number of iframe elements |
| `has_submit_button` | Submit button presence |
| `num_hidden_fields` | Hidden input fields |

## Requirements

- Python 3.8+
- TensorFlow 2.8+
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- tqdm
- Keras Tuner (optional, for hyperparameter tuning)

### Installation

```bash
pip install -r requirements.txt
```

## Dataset

This project uses the [Mendeley Phishing Websites Dataset](https://data.mendeley.com/datasets/n96ncsr5g4/1). The dataset should be structured as follows:

```
Dataset/
├── index.sql
├── dataset_part_1/
│   └── dataset-part-1/
│       └── *.html
├── dataset_part_2/
│   └── dataset-part-2/
│       └── *.html
└── ... (dataset_part_3 to dataset_part_8)
```

## Usage

### Training

1. Ensure the dataset is in the correct structure
2. Open `phishing_cnn_hybrid.ipynb` in Jupyter Notebook or VS Code
3. Run all cells sequentially

The notebook will:
- Parse SQL index and load HTML files
- Preprocess URLs and extract HTML features
- Split data (train/validation/test)
- Train the 3-channel CNN model
- Evaluate and save the model

### Inference

```python
import pickle
import json
from tensorflow import keras

# Load model and tokenizers
model = keras.models.load_model('models/cnn_hybrid/cnn_hybrid_model.keras')

with open('models/cnn_hybrid/url_tokenizer.pkl', 'rb') as f:
    url_tokenizer = pickle.load(f)

with open('models/cnn_hybrid/html_tokenizer.pkl', 'rb') as f:
    html_tokenizer = pickle.load(f)

with open('models/cnn_hybrid/config.json', 'r') as f:
    config = json.load(f)

# Make prediction
result = predict_phishing(
    url="https://example-site.com/login",
    html_content="<html>...</html>",
    model=model,
    url_tokenizer=url_tokenizer,
    html_tokenizer=html_tokenizer,
    config=config
)

print(result)
# Output: {'prediction': 'PHISHING', 'confidence': 0.95, ...}
```

## Model Configuration

Default hyperparameters:

| Parameter | Value |
|-----------|-------|
| URL Max Length | 200 |
| HTML Max Length | 1000 |
| URL Vocabulary Size | 10,000 |
| HTML Vocabulary Size | 20,000 |
| Embedding Dimension | 128 |
| Batch Size | 64 |
| Epochs | 50 |
| Learning Rate | 0.001 |
| Dropout (CNN) | 0.4 |
| Dropout (Dense) | 0.6 |
| L2 Regularization | 0.001 |

## Output Files

After training, the following files are saved to `models/cnn_hybrid/`:

| File | Description |
|------|-------------|
| `cnn_hybrid_model.keras` | Trained model (Keras format) |
| `cnn_hybrid_model.h5` | Trained model (H5 format) |
| `saved_model/` | TensorFlow SavedModel format |
| `best_model.h5` | Best checkpoint during training |
| `url_tokenizer.pkl` | Fitted URL tokenizer |
| `html_tokenizer.pkl` | Fitted HTML tokenizer |
| `config.json` | Model configuration |
| `metrics.json` | Evaluation metrics |
| `training_history.json` | Training history |
| `training_history.png` | Training curves visualization |
| `confusion_matrix.png` | Confusion matrix plot |
| `roc_curve.png` | ROC curve plot |
| `channel_contribution.png` | Channel contribution analysis |

## Hyperparameter Tuning

Optional hyperparameter tuning is available using Keras Tuner with RandomSearch strategy:

```python
USE_TUNER = True  # Enable in the notebook
```

Tuned parameters:
- `embedding_dim`: [64, 128, 256]
- `filters`: [64, 128, 256]
- `dropout_cnn`: [0.3, 0.6]
- `dropout_dense`: [0.4, 0.7]
- `learning_rate`: [0.0001, 0.001, 0.01]
- `l2_regularization`: [0.0001, 0.001]

## Performance Metrics

The model is evaluated on:
- Accuracy
- Precision
- Recall
- F1-Score
- AUC-ROC

Target performance: >= 95% for Accuracy, Precision, and F1-Score.

## Project Structure

```
.
├── phishing_cnn_hybrid.ipynb    # Main training notebook
├── requirements.txt             # Python dependencies
├── dataset_processed.csv        # Preprocessed dataset (generated)
├── README.md                    # This file
└── models/
    └── cnn_hybrid/
        ├── cnn_hybrid_model.keras
        ├── cnn_hybrid_model.h5
        ├── saved_model/
        ├── best_model.h5
        ├── url_tokenizer.pkl
        ├── html_tokenizer.pkl
        ├── config.json
        ├── metrics.json
        └── *.png (visualizations)
```

## References

- Dataset: [Mendeley Phishing Websites Dataset](https://data.mendeley.com/datasets/n96ncsr5g4/1)
- Framework: TensorFlow/Keras

## License

This project uses the Mendeley Phishing Websites Dataset. Please refer to the dataset's license for terms of use.

---

Built with TensorFlow/Keras and Python 3.8+
