# L05: Chihuahua or Muffin with CNN

**Course:** ITAI 1378 - Computer Vision, Houston Community College

## Problem Statement
The same chihuahua-vs-muffin problem as L04, but with a convolutional neural network (CNN). CNNs learn spatial features directly from the image instead of treating it as one long vector of pixels. Can that beat the fully connected network?

## Approach
- Dataset: the same train and validation folders as L04.
- Training data augmentation with random flips and rotations.
- CNN in PyTorch, trained with cross-entropy loss and the Adam optimizer (learning rate 0.001) for 10 epochs.
- Evaluated and visualized predictions on the validation set.

## Results
- Final validation accuracy: 56.7% (training accuracy 54.2%).
- Loss stayed around 0.69 for all 10 epochs, which is about what random guessing gives on two classes, so this run did not learn meaningfully.
- This is lower than the roughly 87-90% from the fully connected network in L04.

## Key Findings
- A CNN is not automatically better: with a small dataset and these settings, the simpler network performed better in my runs.
- Training loss that barely moves is a signal to revisit hyperparameters, architecture, or data handling before trusting the model.
- The lab's reflection questions (comparison with L04, the role of convolutional layers, the effect of augmentation, and ethical considerations) are a good starting point for a follow-up run.

## Technologies Used
Python, PyTorch, torchvision, torchsummary, NumPy, Matplotlib, tqdm, Google Colab

## How to Run
Open `L05_Shakya_Unnati_ITAI_1378.ipynb` in Google Colab (File > Upload notebook) and run the cells in order, making sure the dataset folders from the L04 workshop repo are available. A GPU runtime (Runtime > Change runtime type) speeds up training. To run locally, use Python 3.9+ and `pip install -r requirements.txt`.

## Files
- `L05_Shakya_Unnati_ITAI_1378.ipynb` - Colab notebook
- `requirements.txt` - dependencies
- `results/` - saved outputs, plots, and metrics