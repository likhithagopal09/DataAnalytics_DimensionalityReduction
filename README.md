Dimensionality Reduction using PCA
- Objective

Reduce high-dimensional data (Iris dataset with 4 features) to 2 dimensions using Principal Component Analysis (PCA) and visualize the results.

- Dataset

Name: Iris Species Dataset

Description: Classic dataset with 150 samples of iris flowers, each having 4 features:

SepalLengthCm

SepalWidthCm

PetalLengthCm

PetalWidthCm

Target Label: Species (Iris-setosa, Iris-versicolor, Iris-virginica)

- Project Steps

Dataset Selection

Downloaded the Iris dataset from Kaggle.

Data Preprocessing

Dropped unnecessary columns (e.g., Id if present).

Separated features (X) and target labels (y).

Standardized features using StandardScaler.

Dimensionality Reduction with PCA

Applied PCA to reduce from 4D → 2D.

Stored results in a new dataset (pca_df) with PC1, PC2, and Species.

Visualization

Created a 2D scatter plot of the PCA components.

Points colored according to species for easy separation.

- Deliverables

Reduced dataset (pca_df) with 2 principal components.

Scatter plot visualizing the reduced dataset.

- Technologies Used

Python

Pandas – for dataset handling

scikit-learn – PCA and scaling

Matplotlib – for visualization

- Results

The Iris dataset was successfully reduced from 4D → 2D.

The scatter plot shows clear separation between species clusters.


BY AUTHOR - Likhitha Gopal
