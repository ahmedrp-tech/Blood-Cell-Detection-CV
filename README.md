# Counting red and white blood cells with classical computer vision

A computer vision course project that treats blood cell counting as an image processing problem. Given a microscopy image of a blood smear, the notebook segments the cells and estimates how many red cells (RBC) and white cells (WBC) are present, then scores each method against the annotated ground truth by how far the count is off.

The images come from the BCCD (Blood Cell Count Dataset), a set of blood smear micrographs with matching XML annotations.

Five detection approaches are implemented and compared in the same notebook, all with OpenCV and NumPy, so the comparison is of the methods rather than of the libraries.

## The five approaches

| Section | Method |
| --- | --- |
| Original detector | HSV and LAB colour analysis, adaptive thresholding, morphological opening and closing, distance transform, connected components |
| Advanced detector | Hough circle transform for the round red cells, with colour checks to reject false circles |
| Enhanced detector | FFT filtering in the frequency domain, then Otsu thresholding, morphology, distance transform and connected components |
| New technique 1 | Canny edge detection, contour extraction, area filtering to drop noise |
| New technique 2 | K-means segmentation with k=3, then contour analysis |

A separate section puts adaptive thresholding next to Otsu thresholding on the same image so the two behave differently in a way you can see rather than read about.

## Evaluation

- Ground truth comes from XML annotation files in the data set, one per image, with the labelled RBC and WBC counts.
- For every image the notebook computes the absolute counting error for RBC and WBC separately, then the mean absolute error across the data set for each method.
- The final cells compare the methods and discuss which preprocessing choice moved the count the most.

## Run it

```bash
pip install opencv-python numpy pandas matplotlib tqdm
jupyter notebook Final_Notebook.ipynb
```

The BCCD image set is not in the repository. Point the notebook at your copy before running the evaluation:

```python
dataset_root = "YOUR_DATASET_PATH"   # expects JPEGImages/ and Annotations/
```

Images live in `JPEGImages/`, the matching XML annotations in `Annotations/`. The detector sections run on a single image without the data set; only the evaluation and comparison sections need it.

## Status and limits

- **The notebook is committed without saved outputs**, so the repository contains the code and the method comparison, not a results table. Run it against the data set to reproduce numbers.
- Overlapping cells are the main failure mode: every method here counts connected blobs, so two touching red cells read as one. The distance transform helps and does not solve it.
- Thresholds and morphology kernel sizes are tuned per method on the same small set, so the comparison favours whichever method got the most tuning attention. There is no held-out split.
- Classical methods only. A detector or segmentation network would be the next step, not a bigger set of thresholds.
