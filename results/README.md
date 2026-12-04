# Model Evaluation Results

This directory contains the final evaluation results for the
Tattoo, Street Art & None Classifier.

## Final Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 97.14% |
| Best Validation Accuracy | 96.62% |
| Macro F1-Score | 0.9714 |
| Tattoo Recall | 98.68% |
| CPU Inference | 35.35 ms |
| GPU Inference | 7.49 ms |
| Training Duration | 29m 19s |
| Quantized Model Size | 89.99 MB |
| Quantized Test Accuracy | 97.14% |

## Test Evaluation

- Total test images: 1,362
- Correct predictions: 1,323
- Incorrect predictions: 39

## Model Optimization

Dynamic INT8 quantization was applied to the final classification
layer, preserving the original test accuracy while reducing model
storage requirements.

## Error Analysis

The most common classification error involved street art being
classified as unrelated imagery. Grad-CAM visualizations provide
additional insight into influential image regions and potential
classification weaknesses.
