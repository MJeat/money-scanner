# Data Preparation Report
**Project:** Cambodian Banknote AI Recognition and Voice Feedback (ITM-360, AUPP, Group 2)
**Part 1:** Dataset & Preprocessing · **Generated:** 2026-11-26 01:03 · **Dataset:** thychantha/khmer-currency-itc-ams-gen2-c

## 1. Original dataset statistics
| metric | value |
|---|---|
| dataset | thychantha/khmer-currency-itc-ams-gen2-c |
| annotation_format | yolo |
| class_name_source | data.yaml |
| total_files | 4128 |
| total_images | 2062 |
| readable_images | 2061 |
| annotation_files | 2062 |
| images_with_annotation_source | 2062 |
| number_of_classes | 10 |
| class_names | 10000; 1000; 100; 20000; 50000; 5000; 500; 200; 100000; 2000 |
| total_annotations_parsed_ok | 4460 |
| images_with_multiple_boxes | 1038 |
| max_boxes_in_one_image | 18 |
| official_split_folders | train=1805, val=172, test=85 |
| image_formats | JPEG=1943, AVIF=49, WEBP=37, PNG=31, GIF=1 |
| color_modes | RGB=2029, P=20, RGBA=12 |
| channels | 3ch=2029, 1ch=20, 4ch=12 |
| width_min/median/max | 181.0/640/3764.0 |
| height_min/median/max | 79.0/640/2571.0 |
| distinct_resolutions | 288 |
| file_size_KB_min/median/max | 5.5/92.2/3584.8 |
| total_image_MB | 381.06 |
| images_with_exif_rotation | 0 |

| class_id | class_name | images_containing_class | annotations | annotation_pct |
|---|---|---|---|---|
| 0 | 10000 | 332 | 424 | 9.51 |
| 1 | 1000 | 516 | 819 | 18.36 |
| 2 | 100 | 679 | 1191 | 26.7 |
| 3 | 20000 | 161 | 246 | 5.52 |
| 4 | 50000 | 395 | 666 | 14.93 |
| 5 | 5000 | 249 | 269 | 6.03 |
| 6 | 500 | 496 | 624 | 13.99 |
| 7 | 200 | 65 | 94 | 2.11 |
| 8 | 100000 | 89 | 108 | 2.42 |
| 9 | 2000 | 14 | 19 | 0.43 |

## 2. Data quality assessment (14 checks)
| check_no | check | occurrences | affected_files | handling |
|---|---|---|---|---|
| 1 | Corrupted or unreadable images | 1 | 1 | quarantine |
| 2 | Missing annotation files | 0 | 0 | n/a (no occurrences; check executed) |
| 3 | Missing image files (orphan annotations) | 0 | 0 | n/a (no occurrences; check executed) |
| 4 | Empty annotations | 2 | 2 | kept as a background (no-banknote) image |
| 5 | Invalid annotation format | 6 | 3 | converted to its enclosing box |
| 6 | Incorrect class IDs | 8 | 5 | quarantine image |
| 7 | Invalid bounding-box coordinates | 1 | 1 | remove duplicate box |
| 8 | Bounding boxes outside image boundaries | 36 | 36 | clip to image border / quarantine image |
| 9 | Duplicate images (exact) | 189 | 189 | quarantine all copies / removed; kept copy train/images/itc_ams_c_train_01162.jpg / removed; kept copy train/images/itc_ams_c_train_01163.jpg / removed; kept copy train/images/itc_ams_c_train_01169.jpg / removed; kept copy train/images/itc_ams_c_train_01170.jpg / removed; kept copy train/images/itc_ams_c_train_01171.jpg / removed; kept copy train/images/itc_ams_c_train_01172.jpg / removed; kept copy train/images/itc_ams_c_train_01173.jpg / removed; kept copy train/images/itc_ams_c_train_01176.jpg / removed; kept copy train/images/itc_ams_c_train_01180.jpg / removed; kept copy train/images/itc_ams_c_train_01183.jpg / removed; kept copy train/images/itc_ams_c_train_01186.jpg / removed; kept copy train/images/itc_ams_c_train_01189.jpg / removed; kept copy train/images/itc_ams_c_train_01190.jpg / removed; kept copy train/images/itc_ams_c_train_01201.jpg / removed; kept copy train/images/itc_ams_c_train_01204.jpg / removed; kept copy train/images/itc_ams_c_train_01207.jpg / removed; kept copy train/images/itc_ams_c_train_01212.jpg / removed; kept copy train/images/itc_ams_c_train_01217.jpg / removed; kept copy train/images/itc_ams_c_train_01226.jpg / removed; kept copy train/images/itc_ams_c_train_01229.jpg / removed; kept copy train/images/itc_ams_c_train_01230.jpg / removed; kept copy train/images/itc_ams_c_train_01232.jpg / removed; kept copy train/images/itc_ams_c_train_01233.jpg / removed; kept copy train/images/itc_ams_c_train_01234.jpg / removed; kept copy train/images/itc_ams_c_train_01237.jpg / removed; kept copy train/images/itc_ams_c_train_01240.jpg / removed; kept copy train/images/itc_ams_c_train_01241.jpg / removed; kept copy train/images/itc_ams_c_train_01248.jpg / removed; kept copy train/images/itc_ams_c_train_01249.jpg / removed; kept copy train/images/itc_ams_c_train_01251.jpg / removed; kept copy train/images/itc_ams_c_train_01253.jpg / removed; kept copy train/images/itc_ams_c_train_01254.jpg / removed; kept copy train/images/itc_ams_c_train_01255.jpg / removed; kept copy train/images/itc_ams_c_train_01257.jpg / removed; kept copy train/images/itc_ams_c_train_01259.jpg / removed; kept copy train/images/itc_ams_c_train_01262.jpg / removed; kept copy train/images/itc_ams_c_train_01263.jpg / removed; kept copy train/images/itc_ams_c_train_01270.jpeg / removed; kept copy train/images/itc_ams_c_train_01274.jpg / removed; kept copy train/images/itc_ams_c_train_01301.jpg / removed; kept copy train/images/itc_ams_c_train_01302.jpg / removed; kept copy train/images/itc_ams_c_train_01303.jpg / removed; kept copy train/images/itc_ams_c_train_01304.jpg / removed; kept copy train/images/itc_ams_c_train_01306.jpg / removed; kept copy train/images/itc_ams_c_train_01307.jpg / removed; kept copy train/images/itc_ams_c_train_01308.jpg / removed; kept copy train/images/itc_ams_c_train_01309.jpg / removed; kept copy train/images/itc_ams_c_train_01311.jpg / removed; kept copy train/images/itc_ams_c_train_01315.jpg / removed; kept copy train/images/itc_ams_c_train_01316.jpg / removed; kept copy train/images/itc_ams_c_train_01318.jpg / removed; kept copy train/images/itc_ams_c_train_01319.jpg / removed; kept copy train/images/itc_ams_c_train_01326.jpg / removed; kept copy train/images/itc_ams_c_train_01327.jpg / removed; kept copy train/images/itc_ams_c_train_01332.jpg / removed; kept copy train/images/itc_ams_c_train_01337.jpg / removed; kept copy train/images/itc_ams_c_train_01339.jpg / removed; kept copy train/images/itc_ams_c_train_01341.jpg / removed; kept copy train/images/itc_ams_c_train_01347.jpg / removed; kept copy train/images/itc_ams_c_train_01356.jpg / removed; kept copy train/images/itc_ams_c_train_01359.jpg / removed; kept copy train/images/itc_ams_c_train_01363.jpg / removed; kept copy train/images/itc_ams_c_train_01365.jpg / removed; kept copy train/images/itc_ams_c_train_01370.jpg / removed; kept copy train/images/itc_ams_c_train_01371.jpg / removed; kept copy train/images/itc_ams_c_train_01373.jpg / removed; kept copy train/images/itc_ams_c_train_01382.jpg / removed; kept copy train/images/itc_ams_c_train_01383.jpg / removed; kept copy train/images/itc_ams_c_train_01385.jpg / removed; kept copy train/images/itc_ams_c_train_01391.jpg / removed; kept copy train/images/itc_ams_c_train_01392.jpg / removed; kept copy train/images/itc_ams_c_train_01400.jpg / removed; kept copy train/images/itc_ams_c_train_01404.jpg / removed; kept copy train/images/itc_ams_c_train_01405.jpg / removed; kept copy train/images/itc_ams_c_train_01409.jpg / removed; kept copy train/images/itc_ams_c_train_01410.jpg / removed; kept copy train/images/itc_ams_c_train_01415.jpg / removed; kept copy train/images/itc_ams_c_train_01417.jpg / removed; kept copy train/images/itc_ams_c_train_01418.jpg / removed; kept copy train/images/itc_ams_c_train_01419.jpg / removed; kept copy train/images/itc_ams_c_train_01421.jpg / removed; kept copy train/images/itc_ams_c_train_01428.jpg / removed; kept copy train/images/itc_ams_c_train_01437.jpg / removed; kept copy train/images/itc_ams_c_train_01440.jpg / removed; kept copy train/images/itc_ams_c_train_01442.jpg / removed; kept copy train/images/itc_ams_c_train_01448.jpg / removed; kept copy train/images/itc_ams_c_train_01455.jpg / removed; kept copy train/images/itc_ams_c_train_01461.jpg / removed; kept copy train/images/itc_ams_c_train_01464.jpg / removed; kept copy train/images/itc_ams_c_train_01467.jpg / removed; kept copy train/images/itc_ams_c_train_01469.jpg / removed; kept copy train/images/itc_ams_c_train_01474.jpg / removed; kept copy train/images/itc_ams_c_train_01477.jpg / removed; kept copy train/images/itc_ams_c_train_01485.jpg / removed; kept copy train/images/itc_ams_c_train_01487.jpg / removed; kept copy train/images/itc_ams_c_train_01488.jpg / removed; kept copy train/images/itc_ams_c_train_01493.jpg / removed; kept copy train/images/itc_ams_c_train_01494.jpg / removed; kept copy train/images/itc_ams_c_train_01501.jpg / removed; kept copy train/images/itc_ams_c_train_01516.jpg / removed; kept copy train/images/itc_ams_c_train_01521.jpg / removed; kept copy train/images/itc_ams_c_train_01522.jpg / removed; kept copy train/images/itc_ams_c_train_01529.jpg / removed; kept copy train/images/itc_ams_c_train_01534.jpg / removed; kept copy train/images/itc_ams_c_train_01536.jpg / removed; kept copy train/images/itc_ams_c_train_01537.jpg / removed; kept copy train/images/itc_ams_c_train_01538.jpg / removed; kept copy train/images/itc_ams_c_train_01543.jpg / removed; kept copy train/images/itc_ams_c_train_01546.jpg / removed; kept copy train/images/itc_ams_c_train_01550.jpg / removed; kept copy train/images/itc_ams_c_train_01559.jpg / removed; kept copy train/images/itc_ams_c_train_01562.jpg / removed; kept copy train/images/itc_ams_c_train_01571.jpg / removed; kept copy train/images/itc_ams_c_train_01572.jpg / removed; kept copy train/images/itc_ams_c_train_01589.jpg / removed; kept copy train/images/itc_ams_c_train_01606.jpg / removed; kept copy train/images/itc_ams_c_train_01665.jpg / removed; kept copy train/images/itc_ams_c_train_01672.jpg / removed; kept copy train/images/itc_ams_c_train_01733.jpg / removed; kept copy train/images/itc_ams_c_train_01735.jpg / removed; kept copy train/images/itc_ams_c_train_01736.jpg / removed; kept copy train/images/itc_ams_c_train_01737.jpg / removed; kept copy train/images/itc_ams_c_train_01742.jpg / removed; kept copy train/images/itc_ams_c_train_01743.jpg / removed; kept copy train/images/itc_ams_c_train_01745.jpg / removed; kept copy train/images/itc_ams_c_train_01746.jpg / removed; kept copy train/images/itc_ams_c_train_01749.jpg / removed; kept copy train/images/itc_ams_c_train_01753.jpg / removed; kept copy train/images/itc_ams_c_train_01756.jpg / removed; kept copy train/images/itc_ams_c_train_01760.jpg / removed; kept copy train/images/itc_ams_c_train_01761.jpg / removed; kept copy train/images/itc_ams_c_train_01767.jpg / removed; kept copy train/images/itc_ams_c_train_01777.jpg / removed; kept copy train/images/itc_ams_c_train_01780.jpg / removed; kept copy train/images/itc_ams_c_train_01787.jpg / removed; kept copy train/images/itc_ams_c_train_01804.jpg / removed; kept copy train/images/itc_ams_c_train_01805.jpg / removed; kept copy valid/images/itc_ams_c_valid_00148.jpg / status: quarantine (duplicate_label_conflict) / status: quarantine (invalid_annotation:invalid_class_id) / status: quarantine (invalid_annotation:out_of_bounds) / status: usable () |
| 10 | Near-duplicate images | 294 | 164 | kept; grouped into the same split / kept; grouped into the same split; label difference flagged for manual review |
| 11 | Incorrect image-label mapping | 0 | 0 | n/a (no occurrences; check executed) |
| 12 | Unusual image dimensions | 620 | 620 | kept (flag only) / kept; downscaled in Section 8 |
| 13 | Class imbalance | 6 | 6 | reported; stratified split + class weights / sampling recommended for training |
| 14 | Images without annotations | 2 | 2 | background / quarantine |

## 3. Cleaning: before vs after
| metric | before_cleaning | after_cleaning | change |
|---|---|---|---|
| images | 2062 | 1849 | -213 |
| images with banknotes | 2060 | 1848 | -212 |
| background images (empty label) | 2 | 1 | -1 |
| annotations (banknotes) | 4460 | 4077 | -383 |
| corrupted / unreadable images | 1 | 0 | -1 |
| images without annotation | 0 | 0 | 0 |
| exact duplicate images (extra copies) | 183 | 0 | -183 |

| status | status_reason | images |
|---|---|---|
| background | empty_annotation | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01162.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01163.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01169.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01170.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01171.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01172.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01173.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01176.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01180.jpg | 2 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01183.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01186.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01189.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01190.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01201.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01204.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01207.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01212.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01217.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01226.jpg | 2 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01229.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01230.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01232.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01233.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01234.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01237.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01240.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01241.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01248.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01249.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01251.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01253.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01254.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01255.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01257.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01259.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01262.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01263.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01270.jpeg | 2 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01274.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01301.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01302.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01303.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01304.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01306.jpg | 5 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01307.jpg | 2 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01308.jpg | 2 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01309.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01311.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01315.jpg | 2 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01316.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01318.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01319.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01326.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01327.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01332.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01337.jpg | 2 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01339.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01341.jpg | 1 |
| duplicate_removed | duplicate_of:train/images/itc_ams_c_train_01347.jpg | 3 |

_… 84 more rows in the CSV file._

## 4. Image preprocessing
| action | images |
|---|---|
| byte-identical copy | 1762 |
| AVIF->PNG (lossless) | 41 |
| WEBP->PNG (lossless) | 16 |
| P->RGB; PNG->PNG (lossless) | 9 |
| RGBA->RGB; PNG->PNG (lossless) | 6 |
| downscaled 3267×1472->2048×923; re-encoded JPEG q95 4:4:4 | 1 |
| downscaled 3310×1500->2048×928; re-encoded JPEG q95 4:4:4 | 1 |
| downscaled 2054×901->2048×898; re-encoded JPEG q95 4:4:4 | 1 |
| downscaled 2500×1160->2048×950; re-encoded JPEG q95 4:4:4 | 1 |
| P->RGB; GIF->PNG (lossless) | 1 |
| downscaled 3303×1500->2048×930; re-encoded JPEG q95 4:4:4 | 1 |
| downscaled 2059×904->2048×899; re-encoded JPEG q95 4:4:4 | 1 |
| downscaled 3400×1560->2048×940; re-encoded JPEG q95 4:4:4 | 1 |
| downscaled 3000×1399->2048×955; re-encoded JPEG q95 4:4:4 | 1 |
| downscaled 3063×1960->2048×1311; re-encoded JPEG q95 4:4:4 | 1 |
| downscaled 3544×1614->2048×933; re-encoded JPEG q95 4:4:4 | 1 |
| downscaled 3483×1600->2048×941; re-encoded JPEG q95 4:4:4 | 1 |
| downscaled 1764×2571->1405×2048; WEBP->PNG (lossless) | 1 |
| downscaled 3764×1725->2048×939; re-encoded JPEG q95 4:4:4 | 1 |
| P->RGB; downscaled 2500×2500->2048×2048; PNG->PNG (lossless) | 1 |

## 5. Final class distribution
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

## 6. Dataset split
Decision: **resplit** (21 duplicate/near-duplicate/same-source groups span several official splits (leakage); official ratios deviate >5 pp from the proposal's 70/15/15; forced by config). Method: StratifiedGroupKFold(n_splits=20, shuffle=True, random_state=42) + multilabel group coverage refinement.

| split | images | background_images | annotations | leakage_groups | images_pct | target_pct |
|---|---|---|---|---|---|---|
| train | 1294 | 1 | 2879 | 1209 | 69.98 | 70.0 |
| val | 278 | 0 | 593 | 258 | 15.04 | 15.0 |
| test | 277 | 0 | 605 | 257 | 14.98 | 15.0 |
| TOTAL | 1849 | 1 | 4077 | 1724 | 100.0 | 100.0 |

## 7. Final validation
| check | status | detail |
|---|---|---|
| All images open (Pillow + OpenCV, 8-bit RGB) | PASS | 1,849 files, 0 failures [] |
| Number of exported images == number of kept images | PASS | 1,849 exported / 1,849 kept |
| All annotations readable; class ids valid; boxes normalised and inside the image | PASS | 1,849 files / 4,077 boxes, 0 invalid [] |
| Every image has exactly one label file (and vice versa) in every split | PASS | all paired |
| Every exported label matches the validated annotation of its original image | PASS | 1,849 images compared, 0 mismatches |
| No duplicate images remain in the cleaned dataset | PASS | 0 extra copies |
| No identical image appears in two splits (no leakage) | PASS | 0 sets |
| No near-duplicate pair crosses splits (no leakage) | PASS | 0 pairs [] |
| Every duplicate / near-duplicate / same-source group lies in one split | PASS | 1,724 groups |
| Every class is present in train, val and test | PASS | all present |
| data.yaml class list == original class mapping | PASS | 10 classes |
| Required folder structure exists | PASS | ok |
| Original dataset unchanged (SHA-256 of every file) | PASS | 4,128 files, 0 changed, 0 added |
| Ultralytics check_det_dataset accepts data.yaml (format check only, no training) | PASS | nc=10 |

**Result:** all executed checks passed.

## 8. Limitations
- Class names come from: data.yaml. Please confirm that they match the intended Riel denominations before building the voice output.
- Near-duplicates are found with a perceptual hash. Very different photos of the same physical note (another angle or background) cannot be detected and may end up in different splits.
- Augmented copies made by the dataset author (if any) are grouped with their source photo. If such a group falls into val/test, those samples are correlated.
- Real-world wear, damage and lighting variety are limited to what the dataset contains. The dataset has no counterfeit labels.
- 53 images were quarantined instead of relabelled (no label guessing). Manual relabelling could recover some of them.
- The author's official split was not kept (21 duplicate/near-duplicate/same-source groups span several official splits (leakage); official ratios deviate >5 pp from the proposal's 70/15/15; forced by config).
