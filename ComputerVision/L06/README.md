# L06: Object Detection using Transfer Learning

**Course:** ITAI 1378 - Computer Vision, Houston Community College
**Lab template:** Patricia McManus (HCC); completed by Unnati Shakya

## Problem Statement
How do you find what is in an image, where it is, and exactly which pixels belong to it? This lab compares the three core vision tasks (classification, detection, segmentation) and shows how pretrained models solve them without training from scratch.

## Approach
- **Detection:** YOLO11 (Ultralytics), a pretrained real-time detector covering 80 common object categories.
- **Segmentation:** YOLO11-seg for pixel-level instance masks.
- **Foundation model:** Meta's SAM 2, prompted with the boxes YOLO produced.
- Experimented with confidence thresholds and studied Non-Maximum Suppression, IoU, precision, and recall.
- Ran everything on the sample image and then on my own image.

## Results
- No training metrics (pretrained models). On my own image, YOLO detected all the skeletons, but drew two bounding boxes on one of them.
- Confidence scores ranged from 36% to 70%, which I attribute to the dim lighting.

## Key Findings
- **Classification, detection, segmentation:** Classification gives one label for the whole image (landscape or portrait). Detection finds what and where with boxes (people and buses). Segmentation labels pixel by pixel (tumor cells in a scan).
- **NMS:** A cleanup step that merges overlapping boxes around the same object, so YOLO reports each object with as few boxes as possible.
- **IoU:** Measures how much a predicted box or mask overlaps the ground truth, from 0 to 1.
- **Box vs mask:** Boxes are enough for counting objects. Masks are needed when you need a precise shape.
- **SAM 2 vs YOLO:** SAM 2 is prompt-based and outputs no category labels. YOLO is trained on labeled categories and suits common objects where speed and low compute matter. SAM 2 suits unusual objects with no predefined labels.
- **Thresholds and metrics:** A low threshold and high recall fit high-stakes work like medical scans or factory safety monitoring. A high threshold and high precision fit low-risk uses like photo tagging.
- **Midterm idea:** a license plate detector using a Kaggle dataset, extended in the capstone with OCR.
- Background reading: the original YOLO paper, https://arxiv.org/abs/1506.02640

## Technologies Used
Python, Ultralytics (YOLO11, YOLO11-seg, SAM 2), NumPy, Matplotlib, Pillow, Google Colab

## How to Run
Open `L06_Shakya_Unnati_ITAI1378.ipynb` in Google Colab (File > Upload notebook) and run the cells in order. The first cell installs Ultralytics and the model weights download automatically. To run locally, use Python 3.9+ and `pip install -r requirements.txt`.

## Files
- `L06_Shakya_Unnati_ITAI1378.ipynb` - Colab notebook
- `requirements.txt` - dependencies
- `results/` - saved outputs, plots, and metrics