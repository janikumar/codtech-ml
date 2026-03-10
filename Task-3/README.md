# TASK 3: ADVANCED IMAGE CLASSIFICATION SYSTEM (CNN)

*COMPANY* : CODTECH IT SOLUTIONS
*NAME* : JANI KUMAR
*INTERN ID* : CTIS5570
*DOMAIN* : MACHINE LEARNING
*DURATION* : 6 WEEKS
*INTERNSHIP PERIOD* : 09 February 2026 - 23 March 2026
*MENTOR* : Neela Santhosh Kumar

## PROJECT DESCRIPTION

The objective of this project is to implement a high-performance **Convolutional Neural Network (CNN)** for multi-class image classification. Utilizing the **CIFAR-10 dataset**, this implementation moves beyond basic architectures by employing advanced deep learning techniques, including VGG-style blocks, real-time data augmentation, and adaptive learning rate strategies. The goal is to build a robust model capable of identifying objects across ten distinct categories: airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck.

### 1. Advanced CNN Architecture
The architecture is inspired by the VGG network, characterized by its use of repeated convolutional blocks to extract hierarchical features.
*   **Convolutional Blocks**: The model consists of three main blocks. Each block contains two stacked convolutional layers with 3x3 filters. Stacking layers allows the network to learn more complex, non-linear representations compared to single-layer blocks.
*   **Batch Normalization**: Applied after every convolutional layer, batch normalization stabilizes the learning process by normalizing the inputs to each layer. This significantly reduces internal covariate shift and allows for faster training and higher learning rates.
*   **Dropout Regularization**: To prevent overfitting, dropout layers are strategically placed with increasing rates (0.2 to 0.4). This forces the network to learn redundant representations and ensures that no single neuron becomes overly specialized.
*   **Global Average Pooling vs. Flattening**: While the model ends with a dense classifier, the use of multiple pooling layers reduces the spatial dimensions, ensuring the final fully connected layers are efficient and less prone to memorizing the training data.

### 2. Real-Time Data Augmentation
To improve generalization, I implemented a real-time data augmentation pipeline using the `ImageDataGenerator`.
*   **Geometric Transformations**: During training, each image is randomly rotated, shifted, and flipped. This simulates different camera angles and perspectives, ensuring the model becomes invariant to these changes.
*   **Noise Robustness**: By adding random zooms and shears, the model learns to identify objects even when they are partially obscured or distorted. This is crucial for real-world applications where lighting and positioning are never perfect.

### 3. Optimized Training Strategy
Training a deep network requires a sophisticated optimization strategy.
*   **Adam Optimizer**: Used for its adaptive learning rate properties, which help in handling sparse gradients and noisy data.
*   **Adaptive Learning Rates**: I utilized the `ReduceLROnPlateau` callback. This monitors the validation loss and automatically reduces the learning rate by a factor of 0.5 if the model's performance plateaus for 3 epochs. This "fine-tuning" allows the model to settle into the global minimum of the loss surface.
*   **Early Stopping**: To save time and compute resources, the training process automatically terminates if the validation loss does not improve for 5 consecutive epochs, restoring the best weights achieved during the run.

### 4. Comprehensive Evaluation and Visualization
A key part of this advanced task is the use of rich visualizations to interpret model performance.
*   **Learning Curves**: Detailed plots of accuracy and loss over 30 epochs show the convergence behavior and the impact of the learning rate reductions.
*   **Confusion Matrix Heatmap**: Using Seaborn, I generated a 10x10 heatmap that reveals exactly which classes the model confuses. This is essential for error analysis (e.g., identifying if the model struggles more with animals or vehicles).
*   **Precision and Recall Analysis**: A class-wise bar chart visualizes the model's ability to minimize both False Positives and False Negatives. This provides a much deeper understanding than global accuracy alone.
*   **Prediction Grid**: A 4x4 grid of test images displays the actual vs. predicted labels along with the model's confidence percentage, providing a qualitative view of the classification results.

### 5. Conclusion
This project demonstrates a professional-level mastery of Computer Vision. By integrating Batch Normalization, Dropout, and Data Augmentation into a deep VGG-style architecture, we built a system that is not only highly accurate but also resilient to variations in input data. The detailed performance analytics provide a clear roadmap for further model refinement, representing a standard industry workflow for deploying high-stakes deep learning models.
