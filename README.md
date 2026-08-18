# Blood Cell Image Analysis & Counting

## Introduction

This project focuses on analyzing microscopic blood images using **digital image processing and computer vision techniques**.

The system processes blood smear images to identify and estimate the number of **Red Blood Cells (RBCs)** and **White Blood Cells (WBCs)**. Different detection and segmentation methods are implemented in order to study their effectiveness and compare their results with the actual annotated values.

The project is implemented as a **Jupyter Notebook using Python and OpenCV**.

---

## Main Idea

Blood cell counting can be approached as an image-processing problem.

Instead of manually inspecting every microscopic image, the notebook applies a sequence of preprocessing, segmentation, detection, and evaluation operations.

The general process can be represented as:

```text
Input Blood Image
        ↓
Image Preprocessing
        ↓
Segmentation
        ↓
Cell Detection
        ↓
RBC & WBC Counting
        ↓
Ground Truth Comparison
        ↓
Performance Evaluation
```

---

## Implemented Approaches

Several approaches are explored throughout the notebook to detect blood cells.

### Original Detection Method

The first method uses a combination of image-processing operations to separate blood cells from the background.

Some of the main techniques used include:

* HSV color conversion
* Grayscale processing
* Gaussian filtering
* Color masking
* Adaptive Thresholding
* Otsu Thresholding
* Morphological operations
* Distance Transform
* LAB color-space analysis

These operations help isolate different cell regions before estimating RBC and WBC counts.

---

### Hough Circle Detection

Another approach uses the **Hough Circle Transform** to locate circular structures that may represent red blood cells.

Before circle detection, several preprocessing operations are applied, including contrast enhancement and noise reduction.

Color information is also used to validate detected regions and reduce incorrect RBC detections.

---

### Frequency-Based Detection

The notebook also investigates image processing in the **frequency domain**.

The image is transformed using the **Fast Fourier Transform (FFT)** and filtered before applying segmentation techniques.

The resulting image is processed using:

* Otsu Thresholding
* Morphological operations
* Distance Transform
* Connected Components

This provides another way of identifying possible blood-cell regions.

---

### Edge-Based Detection

A Canny-based method is included as an additional experiment.

The main steps are:

```text
Grayscale Image
      ↓
Canny Edge Detection
      ↓
Contour Extraction
      ↓
Area Filtering
      ↓
RBC Candidates
```

Small contours are filtered out to reduce noise.

---

### K-Means Segmentation

The project also experiments with **K-Means clustering** as a segmentation technique.

Image pixels are divided into three clusters (`K = 3`) according to their characteristics.

After clustering, additional thresholding and contour analysis are applied to identify possible cell regions.

---

## Adaptive vs Otsu Thresholding

Two thresholding methods are visually compared in the notebook.

### Adaptive Threshold

Calculates thresholds based on local regions of the image.

### Otsu Threshold

Automatically selects a global threshold based on the image intensity distribution.

The notebook displays the original image together with the outputs of both methods, allowing their segmentation behavior to be compared visually.

---

## Dataset and Annotations

The project works with microscopic blood images and corresponding **XML annotation files**.

The annotation files contain labels identifying:

* RBC
* WBC

The XML files are parsed to determine the actual number of cells in each image.

Expected dataset organization:

```text
Dataset/
├── JPEGImages/
│   ├── image_1.jpg
│   ├── image_2.jpg
│   └── ...
│
└── Annotations/
    ├── image_1.xml
    ├── image_2.xml
    └── ...
```

The dataset location should be specified before running the full evaluation:

```python
dataset_root = "YOUR_DATASET_PATH"
```

---

## Performance Evaluation

The detected cell counts are compared with the values obtained from the XML annotations.

For each image, the system calculates the absolute counting error:

```text
RBC Counting Error =
|Predicted RBCs - Actual RBCs|

WBC Counting Error =
|Predicted WBCs - Actual WBCs|
```

The notebook then calculates the **Mean Absolute Error (MAE)** to summarize the overall performance of each detection approach.

---

## Results

The evaluation produces information such as:

* Actual RBC count
* Predicted RBC count
* RBC counting error
* Actual WBC count
* Predicted WBC count
* WBC counting error

The results of the different detection approaches can then be compared to determine which method provides better counting performance.

Graphs are also generated to make the comparison easier to understand.

---

## Tools & Libraries

The project mainly uses:

| Technology      | Purpose                              |
| --------------- | ------------------------------------ |
| Python          | Main programming language            |
| OpenCV          | Computer vision and image processing |
| NumPy           | Numerical and array operations       |
| Pandas          | Organizing and analyzing results     |
| Matplotlib      | Visualization                        |
| XML ElementTree | Reading annotation files             |
| TQDM            | Displaying evaluation progress       |

---

## Installation

Install the required packages using:

```bash
pip install opencv-python numpy pandas matplotlib tqdm
```

---

## How to Run

1. Download or clone the project.
2. Open `Final_Notebook.ipynb`.
3. Install the required Python libraries.
4. Prepare the dataset.
5. Set the correct dataset directory in `dataset_root`.
6. Run the notebook cells sequentially.
7. Review the generated images, tables, metrics, and graphs.

---

## Key Concepts Covered

This project demonstrates practical usage of several computer-vision concepts:

* Image preprocessing
* Image segmentation
* Color-space analysis
* Thresholding
* Morphological operations
* Edge detection
* Contour analysis
* Hough Circle Transform
* K-Means clustering
* Fast Fourier Transform
* Distance Transform
* Connected Components
* Performance evaluation

---

## Conclusion

The notebook provides an experimental comparison of multiple traditional image-processing techniques for **blood-cell detection and counting**.

By testing different segmentation and detection strategies and comparing their predictions against annotated data, the project demonstrates how computer-vision algorithms can be evaluated for microscopic image analysis.

The results also highlight that the choice of preprocessing and segmentation method can significantly affect the final cell-counting performance.

---

## Possible Future Work

The project can be extended by:

* Improving segmentation of overlapping cells.
* Reducing false-positive detections.
* Fine-tuning detection parameters.
* Adding more evaluation metrics.
* Testing the methods on a larger set of blood images.
* Comparing traditional image processing with deep-learning approaches such as object detection or image segmentation models.
