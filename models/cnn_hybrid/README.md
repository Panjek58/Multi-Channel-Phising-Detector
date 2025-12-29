# Model Artifacts

This folder contains the trained model and associated artifacts.

## Files (Generated after training)

| File | Description | Size |
|------|-------------|------|
| `cnn_hybrid_model.keras` | Trained model (Keras native format) | ~50MB |
| `cnn_hybrid_model.h5` | Trained model (H5 format) | ~50MB |
| `best_model.h5` | Best checkpoint during training | ~50MB |
| `url_tokenizer.pkl` | Fitted URL tokenizer | ~1MB |
| `html_tokenizer.pkl` | Fitted HTML tokenizer | ~5MB |
| `config.json` | Model configuration | <1KB |
| `metrics.json` | Evaluation metrics | <1KB |
| `training_history.json` | Training history data | ~10KB |

## Visualizations (Generated after training)

| File | Description |
|------|-------------|
| `training_history.png` | Training and validation curves |
| `confusion_matrix.png` | Confusion matrix on test set |
| `roc_curve.png` | ROC curve with AUC score |
| `channel_contribution.png` | Channel contribution analysis |

## Subfolders

| Folder | Description |
|--------|-------------|
| `saved_model/` | TensorFlow SavedModel format (for production) |
| `logs/` | TensorBoard logs |
| `hyperparameter_tuning/` | Keras Tuner results (if tuning enabled) |

## Notes

- Model files (`.keras`, `.h5`, `.pkl`) are excluded from git by default
- To include trained models, modify `.gitignore`
- Run the notebook to generate these files
