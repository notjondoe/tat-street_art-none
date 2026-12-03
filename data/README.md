# Dataset Overview


## Dataset Composition

- Total Volume: 13,611 images
- Original Blueprint Dataset: 2,661 images
- Final dataset expanded to increase visual diversity and improve model generalization.

## Classification Categories

- `none`: Traffic signs, billboards, clothing prints, bare skin, and unrelated imagery.
- `tats`: Tattoos, permanent body ink, linework, and pigmentation on human skin.
- `street_art`: Graffiti, murals, spray paint, and urban artwork.

## Data Sources

- Roboflow Universe
- Kaggle
- Zenodo
- Personally captured images

## Dataset Split

| Dataset | Images | Percentage |
|---|---:|---:|
| Training | 10,887 | 80% |
| Validation | 1,362 | 10% |
| Testing | 1,362 | 10% |
| Total | 13,611 | 100% |

The validation and testing datasets each contain 454 images per classification category.

## Data Preparation and Preprocessing

- Images organized into three labeled class folders.
- Input dimensions of 224x224 pixels.
- RGB image conversion.
- ImageNet normalization.
- Random resized cropping during training.
- Random horizontal flipping.
- Random rotation up to 15 degrees.
- Color jitter for brightness, contrast, and saturation.

## Dataset Limitations

Visual similarities between tattoos, street art, and unrelated artwork can contribute to incorrect classifications. Complex backgrounds and small tattoos remain challenging for whole-image classification.

Future improvements include expanding the dataset with more challenging examples and exploring object detection techniques.

