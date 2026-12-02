# L03: Using Classic ML in Computer Vision

**Course:** ITAI 1378 - Computer Vision, Houston Community College

## Problem Statement
Can classical (non-deep-learning) machine learning recognize which of 40 people appears in a face photo when there are only 10 images per person? The lab also shows why a model with 99% training accuracy can fail on new images.

## Approach
- Dataset: Olivetti faces, 400 images (40 people, 10 each, 64x64 pixels).
- Split into training, validation, and test sets (60/20/20, stratified by person).
- Extracted three feature types: raw pixels (4,096 dimensions), HOG (1,764), and LBP (10).
- Trained SVM and Random Forest models on the features and compared training and validation accuracy.

## Results

| Model | Train | Validation | Gap |
|---|---|---|---|
| SVM + HOG | 1.000 | 0.963 | 0.037 |
| SVM + LBP | 0.571 | 0.412 | 0.158 |
| Random Forest + HOG | 1.000 | 0.887 | 0.113 |
| Random Forest + LBP | 1.000 | 0.388 | 0.613 |

I selected **SVM + HOG**: 96.3% validation accuracy with a train/validation gap under 5%.

## Key Findings
- **Small data:** With 10 images per person, a model can memorize specific training images instead of learning general features. Some faces are also easier to separate than others, for example when someone wears glasses.
- **HOG vs raw pixels:** HOG captures shape, edges, and contrast, is more robust to lighting and small expression changes, and cuts dimensionality from 4,096 to 1,764. It can overlook fine detail because it condenses pixels into grid cells.
- **LBP trade-off:** LBP is the most compact (10 dimensions) but loses spatial detail, so HOG is the better choice for faces.
- **Overfitting:** Random Forest with LBP reached 100% training accuracy but only 38.8% validation accuracy. It memorized the training data, like a student who memorizes exam answers and fails when a question changes slightly.
- **Explaining it to a stakeholder:** A candidate who memorized interview answers can look great in the interview and fail on the job. A small gap between training and validation accuracy shows the model learned transferable patterns.
- **If I had more time:** I would expand and diversify the training data.

## Technologies Used
Python, scikit-learn (SVM, Random Forest), scikit-image (HOG, LBP), OpenCV, NumPy, Matplotlib, Seaborn, Google Colab

## How to Run
Open `L03_A_Shakya_Unnati_ITAI_1378.ipynb` in Google Colab (File > Upload notebook) and run the cells in order. The dataset downloads automatically through scikit-learn. To run locally, use Python 3.9+, run `pip install -r requirements.txt`, and open the notebook in Jupyter.

## Files
- `L03_A_Shakya_Unnati_ITAI_1378.ipynb` - Colab notebook
- `requirements.txt` - dependencies
- `results/` - saved outputs, plots, and metrics