# Custom Object Dataset

## Overview
This dataset was created from images in the COCO val2017 collection. It contains **150 images** across five classes, with 30 images per class.

Each image contains only one of the five selected classes, although it may show more than one object of that class. Each object is annotated with a class label, a bounding box and segmentation data in COCO JSON format.

## Classes

| New label | Class    | Original COCO ID |
|-----------|----------|------------------|
| 1         | Airplane | 5                |
| 2         | Bus      | 6                |
| 3         | Cat      | 17               |
| 4         | Dog      | 18               |
| 5         | Pizza    | 59               |

## Dataset Split
The images were divided in a 70:20:10 ratio, with the same number of images per class in each set. No image file appears more than once across the sets.

| Class     | Train   | Validation | Test   | Total   |
|-----------|---------|------------|--------|---------|
| Airplane  | 21      | 6          | 3      | 30      |
| Bus       | 21      | 6          | 3      | 30      |
| Cat       | 21      | 6          | 3      | 30      |
| Dog       | 21      | 6          | 3      | 30      |
| Pizza     | 21      | 6          | 3      | 30      |
| **Total** | **105** | **30**     | **15** | **150** |

Annotated objects: 136 (train), 42 (validation), 35 (test), 213 in total.

## Folder Structure

```
.
├── train/          # 105 images
├── val/            # 30 images
├── test/           # 15 images
├── train.json      # training annotations
├── val.json        # validation annotations
├── test.json       # test annotations
└── label_map.json  # COCO ID to new label mapping
```

The annotation files keep the original COCO category IDs. Use `label_map.json` to convert them to labels 1 to 5.
