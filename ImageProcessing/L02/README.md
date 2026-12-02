# L02: Image Processing Fundamentals

**Course:** ITAI 1378 - Computer Vision, Houston Community College

## Problem Statement
Before any model can learn from images, you need to understand how a computer sees one. This lab answers: how are images stored as numbers, and how can classic operations change or analyze them?

## Approach
Hands-on exercises with OpenCV, Pillow, NumPy, and Matplotlib:
- Loaded an image and inspected its shape, data type, and pixel value range (images as matrices).
- Separated the Red, Green, and Blue channels and plotted their histograms.
- Converted to grayscale and applied filters such as blur and sharpen.
- Combined several operations and connected them to modern AI image tools.

I repeated the processing on my own image ("Landscape"), which is heavily skewed toward red.

## Results
This is a qualitative lab, so there are no accuracy metrics. On my red-heavy image, the pixel matrix looked off center and was pushed far toward the top for the red component. Grayscale conversion, blur, and sharpen all ran successfully on it.

## Key Findings
- Images are matrices of numbers, so every color change or filter is a calculation on those numbers.
- An image's color balance shows up directly in its channel values: my red-heavy landscape shifted the red channel's pixel distribution.

## Technologies Used
Python, OpenCV, Pillow, NumPy, Matplotlib, Google Colab

## How to Run
Open `L02_Shakya_Unnati_ITAI1378.ipynb` in Google Colab (File > Upload notebook) and run the cells in order. The notebook uses Colab's file upload, so Colab is the easiest option. To run locally you need Python 3.9+ and `pip install -r requirements.txt`, and you must remove the `google.colab` import.

## Files
- `L02_Shakya_Unnati_ITAI1378.ipynb` - Colab notebook
- `requirements.txt` - dependencies
- `results/` - saved outputs, plots, and metrics