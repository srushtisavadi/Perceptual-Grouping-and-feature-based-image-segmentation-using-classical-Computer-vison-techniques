# Computer Vision – Feature Extraction and Image Segmentation

## Project Overview

This project demonstrates computer vision techniques for image preprocessing, multi-scale image representation, local feature extraction, dimensionality reduction, feature clustering, and perceptual grouping using the BSDS500 dataset.

## Objectives

- Perform image preprocessing using grayscale conversion and Gaussian smoothing.
- Generate multi-scale image representations using Gaussian pyramids.
- Extract local image features using SIFT.
- Reduce feature dimensionality using PCA.
- Group similar image features using K-Means clustering.
- Perform image segmentation using SLIC superpixels.
- Visualize and analyze extracted features and segmented regions.

## Technologies Used

- Python
- OpenCV
- NumPy
- Scikit-image
- Scikit-learn
- Matplotlib
- Google Colab
- Jupyter Notebook

## Dataset

The project uses the Berkeley Segmentation Dataset (BSDS500), a benchmark dataset for image segmentation and computer vision applications.

## Methodology

1. **Image Preprocessing:** Converts the input image to grayscale and applies Gaussian smoothing to reduce noise.
2. **Gaussian Pyramid:** Generates three image levels at different resolutions.
3. **SIFT Feature Extraction:** Detects keypoints and extracts local feature descriptors.
4. **Principal Component Analysis (PCA):** Reduces SIFT descriptors from 128 dimensions to 20 dimensions.
5. **K-Means Clustering:** Groups extracted features into five clusters based on feature similarity.
6. **SLIC Superpixel Segmentation:** Divides the image into approximately 300 visually coherent regions with a compactness value of 15.
7. **Visualization:** Displays local features, segmented regions, and clustered feature representations.

## Project Workflow

Input Image → Grayscale Conversion → Gaussian Smoothing → Gaussian Pyramid → SIFT Feature Extraction → PCA → K-Means Clustering

Input Image → SLIC Superpixel Segmentation → Perceptual Grouping

## Key Features

- Multi-scale image representation
- Local feature detection and extraction
- Feature dimensionality reduction
- Unsupervised feature clustering
- Superpixel-based image segmentation
- Comparative visualization of computer vision techniques

## Applications

- Object recognition
- Image segmentation
- Image matching
- Pattern recognition
- Visual scene understanding
- Image analysis

## How to Run

1. Open the notebook in Google Colab.
2. Execute the library installation cell.
3. Download and extract the BSDS500 dataset using the provided commands.
4. Execute the notebook cells sequentially.
5. View the extracted features, superpixel segmentation, and clustering visualizations.

## Conclusion

This project demonstrates the integration of classical computer vision and unsupervised machine learning techniques to extract, reduce, cluster, and segment visual information. It provides a practical understanding of image representation, feature analysis, and perceptual grouping.
