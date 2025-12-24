# Medical Image Processing - Chest X-Ray

This repo contains some exercises on **Chest X-Ray Pneumonia** image processing. Just playing around with image enhancement techniques to see how we can clean up the X-rays and reduce noise.

## What's inside?

The notebook `exercise_2.ipynb` covers a few things:

1.  **Noise Reduction:** Trying out **Mean Filters** with different kernel sizes (3x3, 5x5, 7x7) to see what happens.
2.  **Checking Results:** Checking the trade-off between smoothing out the noise and keeping the important edges sharp.
3.  **Simulation:** Adding some fake Gaussian noise to the images and then trying to fix it with **Gaussian Blur** and **Unsharp Masking**.

## Tech Stack

*   Python
*   OpenCV, NumPy, Matplotlib
*   Pydicom & Scikit-Image

## How to run

Clone the repo and install the dependencies:
```bash
pip install numpy matplotlib opencv-python scikit-image pydicom
```
Then just fire up Jupyter or Colab and run the notebook.

---
**Author:** [Wirandy]
