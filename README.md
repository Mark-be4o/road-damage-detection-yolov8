# Road Damage Detection with YOLOv8

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Ultralytics](https://img.shields.io/badge/Ultralytics-YOLOv8-00FFFF?logo=yolo&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-object_detection-EE4C2C?logo=pytorch&logoColor=white)

Object detection of road damage on the RDD-2022 dataset using a YOLOv8n model (Ultralytics) fine-tuned from COCO-pretrained weights. The notebook explores the dataset, draws the ground-truth boxes, writes the YOLO data config and launches training.

> **Status:** the saved notebook is a **one-epoch CPU smoke test**. It ran on a Kaggle CPU-only runtime with `epochs=1`, and the saved output of the training cell stops during setup, so **no epoch metrics (mAP, precision, recall, loss) were recorded** and the model was never evaluated. No detection results are claimed here.

## Highlights

- **Dataset checked from the saved output:** the `RDD_SPLIT` folder has `train`, `val` and `test` splits with **26,869 / 5,758 / 5,758** images (38,385 in total).
- **Five damage classes:** Longitudinal Crack, Transverse Crack, Alligator Crack, Other Corruption, Pothole.
- **Model:** YOLOv8n, 3,011,823 parameters (8.2 GFLOPs) with the 5-class head; 319 of 355 layers' weights were transferred from the pretrained checkpoint.
- **Training config in the notebook:** 1 epoch, image size 640, batch 8, 2 workers (a pipeline test, not a tuned run).
- **Ground-truth visualisation:** a helper draws the YOLO-format boxes and class names on training images.

## Dataset

[RDD-2022 on Kaggle](https://www.kaggle.com/datasets/aliabdelmenam/rdd-2022) (`RDD_SPLIT`, YOLO-format images and labels with train / val / test folders). The dataset is **not included** in this repo.

## Results

No results are recorded. The training cell's saved output ends after the Ultralytics slow-storage warning, with no per-epoch table and no validation metrics. Run the notebook on a GPU with more epochs, then evaluate with `model.val()` on the validation and test splits.

## Project structure

```
road-damage-detection-yolov8/
├── road_damage_detection_yolov8.ipynb
├── requirements.txt
└── README.md
```

## Getting started

```bash
git clone https://github.com/Mark-be4o/road-damage-detection-yolov8.git
cd road-damage-detection-yolov8
pip install -r requirements.txt
jupyter notebook
```

**Data.** The notebook was written for Kaggle and reads the dataset from `/kaggle/input/datasets/aliabdelmenam/rdd-2022/RDD_SPLIT` and writes `data.yaml` to `/kaggle/working/`. To run it elsewhere, download the dataset from Kaggle and change `DATASET_DIR` and `yaml_path` in the notebook.

## Next steps

- Train on a GPU for a realistic number of epochs and record mAP@50, mAP@50-95, precision and recall per class.
- Evaluate once on the held-out test split and show example predictions (the notebook currently only draws ground-truth boxes).
- Look at class balance across the five damage types and compare YOLOv8n with larger variants.

## License

MIT, see [LICENSE](LICENSE).

## Author

Mark Ayman · [GitHub](https://github.com/Mark-be4o)
