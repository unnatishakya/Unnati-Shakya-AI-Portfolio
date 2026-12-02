# L04: Chihuahua or Muffin

**Course:** ITAI 1378 - Computer Vision, Houston Community College

## Problem Statement
Chihuahuas and muffins can look strikingly alike. Can a neural network learn to tell them apart from images alone? This is the first neural network of the course.

## Approach
- Dataset: 120 training and 30 validation images from the instructor-provided workshop repo.
- Model: a fully connected PyTorch network. The 224x224x3 image is flattened and passed through layers of 128, 64, and 32 units to a 2-class output (ReLU activations).
- Evaluated predictions on the validation set with a confusion matrix.
- Experimented with hyperparameters to improve validation accuracy.

## Results
- Increasing training from 3 to 10 epochs raised accuracy from 80% to 90% (27 of 30 validation images correct: 2 muffins predicted as chihuahuas, 1 chihuahua predicted as a muffin).
- Lowering the learning rate from 0.1 to 0.01, adding another layer, and adding a 15-degree rotation augmentation all made the model worse, so I removed them.
- Results vary between runs because the weights are randomly initialized. A later logged run ended at 86.7% validation accuracy.

## Key Findings
More training helped, but not every change was an improvement, so changes need to be tested one at a time. The confusion matrix (true and false positives and negatives) showed which kind of mistake the model was making, which accuracy alone hides. Run-to-run variation means a single result should not be over-trusted.

## Technologies Used
Python, PyTorch, torchvision, scikit-learn, NumPy, Matplotlib, Seaborn, Pillow, Google Colab

## How to Run
Open `L04_Shakya_Unnati_ITAI_1378.ipynb` in Google Colab (File > Upload notebook) and run the cells in order. The first cell clones the workshop repo that contains the dataset. A GPU runtime is optional. To run locally, use Python 3.9+ and `pip install -r requirements.txt`, and clone the dataset repo referenced in the first cell.

## Files
- `L04_Shakya_Unnati_ITAI_1378.ipynb` - Colab notebook
- `requirements.txt` - dependencies
- `results/` - saved outputs, plots, and metrics