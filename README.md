# Custom K-Means Clustering: Iris & Starlight Analysis

Overview
This repository contains a custom implementation of the K-Means clustering algorithm developed from scratch in Python . The primary goal of this project was to understand the mechanical and mathematical process of unsupervised clustering without using high-level libraries (e.g., `sklearn.cluster`) for the core K-Means logic.

The custom algorithm was applied to two distinct problems:
1.  HW3 Part 1: Iris Clustering (Benchmark)
2.  HW3 Part 2: Starlight Curves Clustering (High-Dimensional Time Series)

Custom K-Means Implementation (`KMeans` Class)

The core clustering logic is implemented in a custom Python class, relying only on NumPy for optimized matrix operations and distance calculations.

* Distance Metric: Uses Euclidean Distance to measure similarity between points and centroids.
* Initialization: Employs a Random Initialization strategy, selecting K data points as initial centroids.
* Optimization: To mitigate the sensitivity of K-Means to initial placement, the algorithm uses a "Best of N" restart strategy (running the model 20 times) and selects the result with the lowest Sum of Squared Errors (SSE).
* Robustness: Includes explicit handling for Empty Clusters by retaining the previous centroid position if no points are assigned to it during an iteration.
* Convergence: Iterations stop when centroids stabilize, checked using `np.allclose`.


Part 2: Starlight Curves Clustering

This was the main assignment challenge, involving high-dimensional time-series data representing the brightness of celestial objects over time.

* Data Structure: 8,236 instances, each with 1,024 features.
* Preprocessing: The data was first Standardized (`StandardScaler`) to ensure all time steps contributed equally.
* Dimensionality Reduction: Principal Component Analysis (PCA) was strategically used to reduce the 1,024 features down to 50 principal components (d=50), which effectively reduced noise and made the Euclidean distance metric more meaningful in this high-dimensional space.
* Analysis: The project confirms $K=3$ using the Elbow Method (SSE vs. K=1 to 10) and interprets the results by visualizing the three final cluster centroids, which represent distinct patterns of stellar variability (e.g., smooth wave, sharp asymmetric peak, double-peak).


Repository Structure


├── src/
│   └── HW3-LATEST1.ipynb   # Jupyter Notebook containing the KMeans class,
│                           # data loading, preprocessing, and execution logic.
├── data
│   ├── iris.txt            # Iris dataset (4 features)
│   └── StarLightCurves.csv # Starlight curves dataset (1024 features)
├── output
│   ├── iris_clusters_final2.txt     # Final cluster assignments for Iris
│   └── starlight_cluster_final2.txt # Final cluster assignments for Starlight
└── HW3-report.docx         # Project Report (detailed analysis and plots)
└── README.md