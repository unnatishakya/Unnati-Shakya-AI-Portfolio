# L08: Visual Language Models (VLMs)

**Course:** ITAI 1378 - Computer Vision, Houston Community College
**Lab template:** Patricia McManus (HCC); completed by Unnati Shakya

## Problem Statement
Visual language models let you "talk to" an image, but can a small open model be trusted for real workplace tasks like alt text, reading charts, and describing product photos? This lab tests that and audits the model's reliability.

## Approach
- Sliced an image into a Vision Transformer style patch grid to see how a ViT reads an image.
- Loaded SmolVLM-500M-Instruct (Hugging Face Transformers) and interviewed images with three questions of increasing difficulty.
- Switched tasks through prompting alone, wrote alt text with basic and professional prompts, and read a chart I built myself so the ground truth was known.
- Ran a hallucination hunt with leading questions, then wrote a deployment audit memo.

## Results
- **Patch size:** 48-pixel patches give more detail than 96-pixel patches but a longer sequence, so they take longer to process.
- **Chart reading:** the model got 2 of 3 answers right.
- **Hallucination:** the model gave wrong answers to the majority of the leading questions. Asked about a nonexistent "banana flavor," it confirmed the product in all three test images.
- **Audit verdict:** DO NOT DEPLOY unsupervised for customer-facing tasks, because the model accepts false premises and would produce incorrect product information.

## Key Findings
- **Prompting matters:** The same model gave much more detailed answers with a better prompt. Style and mood questions got the weakest answers because they need several visual cues.
- **Specialist vs VLM:** Specialist models are faster and better at spatial tasks like bounding boxes. A VLM is more flexible and recognizes arbitrary objects.
- **Where hallucination comes from:** I suspect the language model, because it kept seeing a dog that was never in the picture and tried to complete the sequence anyway.
- **Workplace impact:** Fewer specialist models to maintain, but new problems: prompt engineering, hallucination auditing, and output monitoring.
- **Constrained outputs:** Asking for "just a number" gives exact structured output instead of conversational filler, which software needs.
- **Small vs frontier models:** Frontier models handle variety better. A small local model fits a small business doing high-volume, repetitive tasks.
- **Ground truth:** Building the chart myself meant I knew the right answers. Without known answers there is no benchmark to tell whether the model is hallucinating.
- **Wrong vs hallucinating:** When a model is wrong you can change the input and get a right answer. When it hallucinates it invents data to answer, which is harder to catch.
- **What changed my mind:** I did not expect the model to hallucinate so badly just because the same question was worded differently.

## Technologies Used
Python, PyTorch, Hugging Face Transformers, Accelerate, SmolVLM-500M-Instruct, Pillow, Matplotlib, Google Colab

## How to Run
Open `L08_Shakya_Unnati_ITAI1378.ipynb` in Google Colab (File > Upload notebook) and run the cells in order. The model is small enough for the free Colab runtime and downloads on first run. To run locally, use Python 3.9+ and `pip install -r requirements.txt`; a GPU is helpful but not required.

## Files
- `L08_Shakya_Unnati_ITAI1378.ipynb` - Colab notebook
- `requirements.txt` - dependencies
- `results/` - saved outputs, plots, and metrics