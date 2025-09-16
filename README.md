# Bubble Tag Fingerprint Extraction

This project extracts unique bubble patterns from images of **bubble-based security tags**.  
The goal is to use **bubble geometry** as a physical fingerprint, enabling unique identification and authentication.

## 🚀 Features

- **Robust Bubble Detection**  
  Uses `cv2.SimpleBlobDetector` with configurable filters (size, circularity, contrast) to detect bubbles more reliably than basic contour or Hough methods.

- **Feature Extraction for Fingerprints**  
  For each detected bubble, the following properties are extracted:
  - `(x, y)` position normalized to tag center
  - Radius (size)
  - Intensity/contrast (proxy for depth)
  - Shape descriptors (solidity, eccentricity)
  - Relative distances to nearest neighbors

- **Statistical Insights**  
  - Bubble size distribution  
  - Bubble density  
  - Shape irregularity metrics  

- **Export Results**  
  - Annotated images with bubble indices  
  - JSON file containing extracted bubble features  