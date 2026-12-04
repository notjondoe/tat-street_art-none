[README.md](https://github.com/user-attachments/files/35841539/README.md)
# Tattoo, Street Art & None Classifier

A transfer-learning computer vision system for distinguishing tattoos, street art, and unrelated imagery, with interactive predictions and Grad-CAM visualization.

- **Author:** Jonathan S. Aldana
- **Course:** ITAI 1378 — Final Project
- **Institution:** Houston City College
- **Tier:** Tier 1: Core (Single-Task CNN)

## 1. Problem Statement

Tattoo designs can resemble graffiti, murals, clothing graphics, and other artistic imagery. This visual similarity makes automated image sorting challenging. The project explores a three-class classifier as a proof of concept for visual triage, potentially supporting human review of physical markings in large image collections. It does not identify individuals, match tattoos to identities, or establish forensic reliability.

## 2. Solution Pipeline

1. **Input and preprocessing:** Convert images to RGB, transform to 224 × 224 pixels, and normalize using ImageNet statistics.
2. **Feature extraction:** Use an ImageNet-pretrained ResNet50 with frozen pretrained parameters.
3. **Classification:** Train a custom linear layer mapping 2,048 features to three logits. Apply softmax during inference to obtain class probabilities.
4. **Interactive output:** Gradio displays probabilities for `none`, `street_art`, and `tats`, alongside a Grad-CAM heatmap generated from the final residual block.

## 3. Technical Approach

| Component | Final configuration |
|---|---|
| Model | ResNet50 transfer learning |
| Framework | PyTorch / Torchvision |
| Environment | Local Jupyter Notebook |
| GPU | NVIDIA GeForce RTX 4060 Ti, CUDA |
| Optimizer | Adam, learning rate 0.001 |
| Loss | Cross-entropy |
| Batch size | 32 |
| Epochs | 8 |
| Checkpoint selection | Highest validation accuracy |
| Augmentation | Random resized crop, horizontal flip, rotation, color jitter |
| Interface | Gradio |
| Explainability | Grad-CAM with OpenCV overlay |

## 4. Dataset

The original Blueprint dataset contained 2,661 images. The final dataset was expanded to 13,611 images to increase visual diversity.

| Split | Images | Approximate share |
|---|---:|---:|
| Training | 10,887 | 80% |
| Validation | 1,362 | 10% |
| Testing | 1,362 | 10% |
| Total | 13,611 | 100% |

For the complete dataset inventory, original source links, and attribution, see [Dataset Documentation](data/README.md).

The classes are `none` (unrelated imagery), `street_art` (graffiti, murals and urban artwork), and `tats` (tattoos on human skin). Validation and test sets each contain 454 images per class. Sources include Roboflow Universe, Kaggle, Zenodo and personally captured images. See [dataset documentation](data/README.md).

## 5. Results vs. Blueprint Targets

| Metric | Blueprint target | Final result |
|---|---:|---:|
| Overall test accuracy | 80% | 97.14% |
| Minimum per-class recall | Above 75% | 95.15% |
| Macro F1-score | ≥ 0.78 | 0.9714 |
| Tattoo recall | ≥ 85% | 98.68% |
| CPU inference (FP32) | < 200 ms | 35.35 ms/image |
| GPU inference (FP32) | < 25 ms | 7.49 ms/image |
| Partially quantized checkpoint size | < 100 MB | 89.99 MB |

Training duration: 29 minutes 19 seconds. Best validation accuracy: 96.62%. All seven listed numerical targets were met. The original Blueprint described a per-class accuracy threshold; here it is operationalized as per-class recall (correct predictions among actual examples of each class).

### Test classification report (FP32)

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| none | 0.9527 | 0.9758 | 0.9641 | 454 |
| street_art | 0.9730 | 0.9515 | 0.9621 | 454 |
| tats | 0.9890 | 0.9868 | 0.9879 | 454 |
| Macro average | 0.9715 | 0.9714 | 0.9714 | 1,362 |

### Quantization

Dynamic INT8 quantization was applied only to the final linear classification layer, not the entire ResNet50 backbone. The FP32 model remains the model used for the Gradio/Grad-CAM interface.

| Metric | FP32 | INT8 classification head |
|---|---:|---:|
| Test accuracy | 97.14% | 97.14% |
| Checkpoint size (reported MB; calculated in MiB) | 90.01 | 89.99 |
| CPU inference | 35.35 ms | 34.59 ms |

Latency measurements are local model-forward benchmarks using prepared tensors, not end-to-end application latency. The small observed difference in CPU latency is not a statistically established speedup.

## 6. What Changed From the Blueprint

| Original plan | Final implementation |
|---|---|
| 2,661 images | 13,611 images |
| Google Colab / T4 | Local Jupyter / RTX 4060 Ti |
| Lowest validation loss and early stopping | Eight epochs; highest validation accuracy checkpoint |
| Class predictions and confidence scores | Interactive Gradio interface and Grad-CAM |
| Proposed quantization | Dynamic INT8 quantization of final linear layer |

The original ResNet50 architecture and three target classes were retained.

## 7. Error Analysis and Limitations

Of 1,362 test images, 1,323 were classified correctly and 39 incorrectly. The most frequent error was street art predicted as `none` (19 images). Tattoo recall was 448/454, or 98.68%.

| Actual / Predicted | none | street_art | tats |
|---|---:|---:|---:|
| none | 443 | 9 | 2 |
| street_art | 19 | 432 | 3 |
| tats | 3 | 3 | 448 |

Demonstration failures include graffiti-style tattoos, small tattoos surrounded by decorative graphics, street art within wider street scenes, and framed artwork predicted as street art. Visual context may contribute to these errors. Grad-CAM provides approximate class-related visual explanations, not proof of error causes or precise object localization. The current overlay resizes the heatmap to the original image even though validation preprocessing may center-crop it; spatial alignment can therefore be imperfect. Softmax probabilities are not guarantees of correctness.

Future development could include additional challenging data, independent external evaluation, fine-tuning deeper layers, broader quantization, better heatmap alignment, and tattoo object detection.

## 8. Running the Project

Install a compatible Python environment and PyTorch/Torchvision build for your hardware. For CUDA, use the matching installation instructions at https://pytorch.org/get-started/locally/.

Install remaining dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch Jupyter from the repository root and open the final notebook in `notebooks/`. Ensure `dataset_split/` is available relative to the notebook's working directory, or update `data_dir` to the actual dataset location. Run the setup and training cells if training from scratch, or load a compatible saved FP32 checkpoint into the matching architecture for inference. Run the evaluation and Gradio cells as appropriate. The local Gradio interface uses `http://127.0.0.1:7861` while the notebook server is running.

Dataset images and model checkpoints must be obtained separately unless an authorized distribution location is provided. See the dataset documentation for preparation details.

## 9. Project Resources

- [Demonstration video](https://drive.google.com/file/d/10eIx6QI1LHRUXz3tAj5fxzj1qqjBuxBG/view?usp=sharing)
- [Original Blueprint](docs/proposal.pdf)
- [Final presentation](docs/presentation.pdf)
- [AI usage log](docs/AI_usage_log.md)
- [Notebook folder](notebooks/)
- [Evaluation outputs](results/)

## 10. Acknowledgments

Development tools include Python, PyTorch, Torchvision, Jupyter, CUDA, Gradio, OpenCV, NumPy, Pillow, Matplotlib, Seaborn, and Scikit-learn. Dataset platforms and AI assistance are documented separately. This is an educational proof of concept, not a validated forensic identification system.
