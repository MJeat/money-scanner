# Cambodian Banknote: Cleaned Dataset
ITM-360 Artificial Intelligence, AUPP, Group 2. Part 1 (Dataset & Preprocessing), prepared by Deth Sokunboranich on 2026-11-26.
All numbers were computed by the preprocessing notebook.

## Source
Kaggle: [thychantha/khmer-currency-itc-ams-gen2-c](https://www.kaggle.com/datasets/thychantha/khmer-currency-itc-ams-gen2-c). Annotation format found: **yolo**. The original files were never modified (SHA-256 verified).

## Structure
```
Cambodian_Banknote_Cleaned_Dataset/
├── images/{train,val,test}/     cleaned images
├── labels/{train,val,test}/     YOLO labels: one .txt per image, "class x_center y_center width height" (0-1)
├── data.yaml                    class names + split paths
├── quarantine/                  rejected files, by reason (do NOT train on these)
├── reports/                     statistics, quality report, cleaning log, validation, full report
├── visualizations/              charts and sample images
├── metadata/                    class_mapping.json, dataset_manifest.csv, preprocessing_config.json, augmentation_recommendations.json
└── README.md
```

## What was cleaned
| metric | before_cleaning | after_cleaning | change |
|---|---|---|---|
| images | 2062 | 1849 | -213 |
| images with banknotes | 2060 | 1848 | -212 |
| background images (empty label) | 2 | 1 | -1 |
| annotations (banknotes) | 4460 | 4077 | -383 |
| corrupted / unreadable images | 1 | 0 | -1 |
| images without annotation | 0 | 0 | 0 |
| exact duplicate images (extra copies) | 183 | 0 | -183 |

Every action is listed in `reports/cleaning_log.csv`, and every problem found in `reports/data_quality_report.csv`.

## Classes
| class_id | class_name |
|---|---|
| 0 | 10000 |
| 1 | 1000 |
| 2 | 100 |
| 3 | 20000 |
| 4 | 50000 |
| 5 | 5000 |
| 6 | 500 |
| 7 | 200 |
| 8 | 100000 |
| 9 | 2000 |

## Split
Decision: **resplit** (21 duplicate/near-duplicate/same-source groups span several official splits (leakage); official ratios deviate >5 pp from the proposal's 70/15/15; forced by config). Method: StratifiedGroupKFold(n_splits=20, shuffle=True, random_state=42) + multilabel group coverage refinement. Seed 42. Duplicates and near-duplicates never cross splits.

| split | images | background_images | annotations | leakage_groups | images_pct | target_pct |
|---|---|---|---|---|---|---|
| train | 1294 | 1 | 2879 | 1209 | 69.98 | 70.0 |
| val | 278 | 0 | 593 | 258 | 15.04 | 15.0 |
| test | 277 | 0 | 605 | 257 | 14.98 | 15.0 |
| TOTAL | 1849 | 1 | 4077 | 1724 | 100.0 | 100.0 |

## Images and annotations per class
| class_id | class_name | images_before | images_after | annotations_before | annotations_after | images_train | images_val | images_test | annotations_train | annotations_val | annotations_test | share_pct | train_pct_of_class | val_pct_of_class | test_pct_of_class |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 10000 | 332 | 297 | 424 | 378 | 213 | 40 | 44 | 274 | 47 | 57 | 9.27 | 72.5 | 12.4 | 15.1 |
| 1 | 1000 | 516 | 481 | 819 | 775 | 335 | 73 | 73 | 544 | 119 | 112 | 19.01 | 70.2 | 15.4 | 14.5 |
| 2 | 100 | 679 | 647 | 1191 | 1152 | 458 | 97 | 92 | 820 | 172 | 160 | 28.26 | 71.2 | 14.9 | 13.9 |
| 3 | 20000 | 161 | 143 | 246 | 220 | 100 | 21 | 22 | 158 | 29 | 33 | 5.4 | 71.8 | 13.2 | 15.0 |
| 4 | 50000 | 395 | 360 | 666 | 614 | 252 | 54 | 54 | 431 | 91 | 92 | 15.06 | 70.2 | 14.8 | 15.0 |
| 5 | 5000 | 249 | 222 | 269 | 233 | 153 | 32 | 37 | 160 | 34 | 39 | 5.71 | 68.7 | 14.6 | 16.7 |
| 6 | 500 | 496 | 453 | 624 | 566 | 317 | 68 | 68 | 396 | 85 | 85 | 13.88 | 70.0 | 15.0 | 15.0 |
| 7 | 200 | 65 | 48 | 94 | 67 | 37 | 6 | 5 | 53 | 6 | 8 | 1.64 | 79.1 | 9.0 | 11.9 |
| 8 | 100000 | 89 | 55 | 108 | 61 | 32 | 8 | 15 | 35 | 9 | 17 | 1.5 | 57.4 | 14.8 | 27.9 |
| 9 | 2000 | 14 | 8 | 19 | 11 | 6 | 1 | 1 | 8 | 1 | 2 | 0.27 | 72.7 | 9.1 | 18.2 |

## Preprocessing applied
8-bit RGB, EXIF orientation applied, standardised file names (`NNNNN_<original name>`), JPEGs copied without recompression where possible, other formats -> lossless PNG, long side capped at 2048 px. **No model-specific resizing, normalisation or augmentation.** Those belong in Part 2 (see `metadata/augmentation_recommendations.json`).

## How to load
**YOLO11n:** use `data.yaml` directly. After unzipping, update its `path:` line to the new folder:
```python
import yaml, pathlib
root = pathlib.Path('/content/Cambodian_Banknote_Cleaned_Dataset')    # <- where you unzipped it
cfg = yaml.safe_load(open(root/'data.yaml')); cfg['path'] = str(root)
yaml.safe_dump(cfg, open(root/'data.yaml', 'w'), sort_keys=False, allow_unicode=True)
# model.train(data=str(root/'data.yaml'), fliplr=0.0, seed=42, ...)
```
**MobileNet / ResNet:** each line in `labels/<split>/<image>.txt` gives the class and box of one banknote, so you can cut one crop per box (keep each crop in its image's split). Images with an empty label file contain no banknote.

**Rules for a fair comparison:** use the splits exactly as given; tune on **val**; use **test** only once, for the final comparison; augment the **train** split only; do not use horizontal flips or hue shifts.

## Known limitations
- Class names come from: data.yaml. Please confirm that they match the intended Riel denominations before building the voice output.
- Near-duplicates are found with a perceptual hash. Very different photos of the same physical note (another angle or background) cannot be detected and may end up in different splits.
- Augmented copies made by the dataset author (if any) are grouped with their source photo. If such a group falls into val/test, those samples are correlated.
- Real-world wear, damage and lighting variety are limited to what the dataset contains. The dataset has no counterfeit labels.
- 53 images were quarantined instead of relabelled (no label guessing). Manual relabelling could recover some of them.
- The author's official split was not kept (21 duplicate/near-duplicate/same-source groups span several official splits (leakage); official ratios deviate >5 pp from the proposal's 70/15/15; forced by config).
