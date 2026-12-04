# Dataset Overview


## Dataset Composition

- Total Volume: 13,611 images
- Original Blueprint Dataset: 2,661 images
- Final dataset expanded to increase visual diversity and improve model generalization.

## Classification Categories

- `none`: Traffic signs, billboards, clothing prints, bare skin, and unrelated imagery.
- `tats`: Tattoos, permanent body ink, linework, and pigmentation on human skin.
- `street_art`: Graffiti, murals, spray paint, and urban artwork.

## Data Sources and Attribution

The final dataset consists of 13,611 images collected from publicly available computer vision datasets on Roboflow Universe, Kaggle, and Zenodo, supplemented with personally captured imagery.

Selected images were curated, organized, and relabeled into three classification categories: `none`, `street_art`, and `tats`.

### 1. Background and Negative Samples (`none`)

These datasets provide challenging negative samples, including traffic signs, billboards, human faces, skin conditions, indoor environments, traditional artwork, and architectural surfaces. These examples help the model distinguish tattoos and street art from unrelated visual patterns.

| Dataset | Platform / Contributor | Source |
|---|---|---|
| Road Signs | Roboflow 100 | [Dataset](https://universe.roboflow.com/roboflow-100/road-signs-6ih4y) |
| Road Signs (Version 2) | Roboflow 100 | [Dataset Version](https://universe.roboflow.com/roboflow-100/road-signs-6ih4y/dataset/2) |
| Billboard (Version 1) | Roboflow - fun | [Dataset](https://universe.roboflow.com/fun-j8sts/billboard-xlvz1-ijrev/dataset/1) |
| Billboards | Roboflow - dip-9 | [Source Workspace](https://universe.roboflow.com/dip-9) |
| Masonry (Version 11) | Roboflow - Uni of Birmingham | [Dataset](https://universe.roboflow.com/uni-of-birmingham/masonry/dataset/11) |
| Human Faces | Kaggle - ashwingupta3012 | [Dataset](https://www.kaggle.com/datasets/ashwingupta3012/human-faces) |
| Facial Skin Condition Dataset | Kaggle - unidpro | [Dataset](https://www.kaggle.com/datasets/unidpro/facial-skin-condition-dataset) |
| Cityscape Dataset | Kaggle - electraawais | [Dataset](https://www.kaggle.com/datasets/electraawais/cityscape-dataset) |
| Best Artworks of All Time | Kaggle - ikarus777 | [Dataset](https://www.kaggle.com/datasets/ikarus777/best-artworks-of-all-time) |
| Indoor | Roboflow - indoor-gqdqw | [Potential Dataset Match](https://universe.roboflow.com/indoor-gqdqw/my-first-project-79cwa) |
| Art | Roboflow - pjs | [Dataset](https://universe.roboflow.com/pjs/art-yd7a8) |
| Art | Roboflow - chayan | [Dataset](https://universe.roboflow.com/chayan/art-crhia) |
| Acne Scars | Roboflow - deteksi-azzaq | [Dataset](https://universe.roboflow.com/deteksi-azzaq/acne-scars-u0lvb) |
| Traffic Signs | Roboflow - shagufta-nadaf-l5gdy | [Dataset](https://universe.roboflow.com/shagufta-nadaf-l5gdy/traffic-signs-smofc) |
| Signs | Roboflow - justin-mn2h8 | [Dataset](https://universe.roboflow.com/justin-mn2h8/signs-frk7v) |

### 2. Tattoo Images (`tats`)

These datasets provide examples of permanent body ink, lettering, intricate linework, and artistic designs across various skin textures and body locations.

| Dataset | Platform / Contributor | Source |
|---|---|---|
| Tattoo Detection | Roboflow - TattooDet | [Dataset](https://universe.roboflow.com/tattoodet/tattoo-detection-cbtkn) |
| Tattoo Detection-Updated | Roboflow - zhiwei | [Dataset](https://universe.roboflow.com/zhiwei/tattoo-detection-updated-3cjap) |
| Tattoo | Roboflow - tattoo-khtqg | [Dataset](https://universe.roboflow.com/tattoo-khtqg/tattoo-vjj6k) |
| Tattoos Counter | Roboflow - workspace-ayrtons-test | [Dataset](https://universe.roboflow.com/workspace-ayrtons-test/tattoos-counter) |

### 3. Street Art and Graffiti (`street_art`)

These datasets provide examples of graffiti, urban murals, spray-painted surfaces, artistic lettering, and other forms of street artwork.

| Dataset | Platform / Contributor | Source |
|---|---|---|
| Graffiti | Roboflow - hruts-workspace | [Dataset](https://universe.roboflow.com/hruts-workspace/graffiti-l6az9) |
| Graffiti | Roboflow - graffiti-yzemu | [Dataset](https://universe.roboflow.com/graffiti-yzemu/graffiti-1bdld) |
| Street-Art | Roboflow - peyeno | [Dataset](https://universe.roboflow.com/peyeno/street-art-l6xa3) |
| STORM Graffiti/Tagging Detection Dataset | Zenodo | [Dataset](https://zenodo.org/records/3238357) |

### 4. Personally Captured Imagery

Original photographs captured by Jonathan S. Aldana were incorporated into the dataset to supplement publicly available sources and introduce additional real-world visual diversity.

### Source Summary

| Source Platform | Unique Dataset Sources |
|---|---:|
| Roboflow Universe | 17 |
| Kaggle | 4 |
| Zenodo | 1 |
| Total External Datasets | 22 |

The Road Signs project and its Version 2 link are counted as one dataset source. Personally captured images are supplemental to the external datasets.

### Data Collection and Adaptation

The external datasets were selected to provide diverse visual characteristics relevant to the classification task. Images were curated and organized into the three target categories for compatibility with the custom ResNet50 classification pipeline.

The combined dataset was expanded from the original Blueprint of 2,661 images to a final total of 13,611 images.

Individual source contribution counts are not reported because the final number of retained images from each external dataset was not independently recorded.

### Licensing and Responsible Data Usage

All external datasets remain subject to their respective licenses, attribution requirements, and original ownership rights.

The original dataset creators and contributors are acknowledged through the source links provided above. Selected images were adapted through class relabeling, preprocessing, and training-time augmentation for this academic image classification project.

The complete combined raw image dataset is not redistributed through this repository. Users seeking to reproduce the project should obtain the original datasets directly from their respective providers and review the applicable licensing and usage requirements.

Some original dataset licenses and project URLs could not be independently verified. The Indoor dataset link represents a potential match, while the Billboards source from dip-9 links to its original workspace.

This project was developed for academic and educational purposes as part of ITAI 1378 at Houston City College.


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

