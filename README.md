Project Description:

A comparative study evaluating the performance of a Deep Learning approach (Convolutional Neural Network) against a traditional Machine Learning model (Random Forest Classifier) using the Fashion-MNIST dataset. The project analyzes both models across several metrics, including training time, testing accuracy, and category-specific performance using confusion matrices.

Key Features:

- Dataset: Utilizes the Zalando Fashion-MNIST dataset containing 70,000 grayscale images across 10 fashion categories.

- CNN Architecture: Implements a multi-layer network featuring Conv2D, MaxPooling2D, Dropout, and Dense layers to extract spatial features.

- Random Forest: Implements an ensemble model using 100 estimators for rapid classification.

- Evaluation Metrics: Provides a detailed breakdown of accuracy, precision, and recall, specifically highlighting the differences between model generalization and overfitting.

- Performance Analysis: Identifies specific classification challenges, such as the high confusion rate between "Shirt" and "T-shirt/Top" categories due to structural similarities.
