# Pencil Sketch with Python

Turns a grayscale input into a pencil-like drawing by combining edge and shading effects.

## How it works

1. Generate a sample image locally and convert it to grayscale.
2. Use Gaussian smoothing at different scales, local gradients, and a shading term to build the drawing.
3. Display the input and sketch side by side. The final cell shows how to try a local image of your own.

## Run locally

**Stack:** Python, Jupyter Notebook, NumPy, Matplotlib, Pillow.

1. Download or clone this repository and open its folder in a terminal.
2. Install dependencies, then open the notebook:

   ```bash
   python -m pip install notebook numpy matplotlib pillow
   jupyter notebook pencil-sketch-image-reimplementation.ipynb
   ```

3. Run the cells from top to bottom. No separate dataset is required.

## Repository layout

- [`pencil-sketch-image-reimplementation.ipynb`](pencil-sketch-image-reimplementation.ipynb): Project notebook.

## Scope

This is a deterministic filter, not a machine learning or generative model. No downloaded sample image is needed.

This notebook is a fresh educational reimplementation of the project idea. It does not include copied tutorial code, credentials, or saved results.
