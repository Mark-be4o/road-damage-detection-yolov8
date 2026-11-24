# Road Damage Detection Yolov8

Road damage detection with YOLOv8 on the RDD-2022 dataset.

## What it does

Trains a YOLOv8 detector to find road damage in images. Prepares the dataset config, trains with Ultralytics and visualizes predictions.

## Files

- `road_damage_detection_yolov8.ipynb`

## Tools

Ultralytics YOLOv8, PyTorch, OpenCV, matplotlib

## Dataset

RDD-2022 road damage dataset (Kaggle: aliabdelmenam/rdd-2022), not included.

The dataset is not included in this repo.

## Results

The saved notebook copy has no recorded metrics. Run it to reproduce them.

## How to run

1. Open the notebook in Google Colab or Jupyter.
2. Install dependencies: `pip install -r requirements.txt`.
3. Download the dataset from the link above (some notebooks fetch it with `kagglehub`, which asks for Kaggle credentials) and update the data path if needed.
4. Run all cells.

## Author

Mark Ayman
