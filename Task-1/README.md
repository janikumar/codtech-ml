# TASK 1: DECISION TREE CLASSIFICATION FOR BREAST CANCER DIAGNOSIS

*COMPANY* : CODTECH IT SOLUTIONS
*NAME* : JANI KUMAR
*INTERN ID* : CTIS5570
*DOMAIN* : MACHINE LEARNING
*DURATION* : 6 WEEKS
*INTERNSHIP PERIOD* : 09 February 2026 - 23 March 2026
*MENTOR* : Neela Santhosh Kumar

## PROJECT DESCRIPTION

The primary objective of this project is to implement and evaluate a Decision Tree classifier, a fundamental yet powerful supervised learning algorithm in the field of machine learning. This specific task utilizes the **Breast Cancer Wisconsin (Diagnostic) Dataset** to build a diagnostic tool capable of distinguishing between malignant (cancerous) and benign (non-cancerous) tumors based on clinical features. Decision trees are particularly valuable in the healthcare sector because they mimic human decision-making processes, providing a clear, hierarchical structure of "if-then" rules that are easy for medical professionals to interpret and validate.

### 1. Understanding the Dataset
The dataset consists of 569 instances, each with 30 numeric features. These features are computed from digitized images of fine needle aspirates (FNA) of breast masses and describe various characteristics of the cell nuclei. Key attributes include the radius, texture, perimeter, area, smoothness, compactness, and concavity of the cells. The target variable is binary: 0 for Malignant and 1 for Benign. Understanding these features is the first step in any machine learning project, as the quality of the data directly impacts the model's predictive power.

### 2. Implementation Methodology
The project follows a standard machine learning workflow, which includes data loading, exploratory analysis, preprocessing, model training, and evaluation.
*   **Data Preparation**: The data is split into training and testing sets (80/20 ratio). Using a stratified split ensures that the proportion of classes remains consistent across both sets, which is crucial for maintaining the reliability of evaluation metrics in medical datasets.
*   **Model Building**: I utilized the `DecisionTreeClassifier` from the Scikit-Learn library. To ensure the model remains interpretable and avoids overfitting (a common issue where the model "memorizes" the training data), I set the `max_depth` parameter to 4. This limits the tree's complexity while allowing it to capture the most significant patterns in the data.
*   **Visualization**: One of the highlights of this task is the visualization of the trained tree. Using the `plot_tree` function, we can see exactly how the model makes decisions—for example, which feature is used at the root node (the most important separator) and how subsequent splits refine the classification.

### 3. Evaluation and Results
To professionally assess the model, multiple metrics were employed:
*   **Accuracy Score**: Provides a general overview of the model's correct predictions.
*   **Confusion Matrix**: A detailed breakdown of True Positives, True Negatives, False Positives, and False Negatives. In a medical context, reducing False Negatives (predicting a tumor is benign when it is actually malignant) is of the highest priority.
*   **Classification Report**: Includes Precision, Recall, and F1-Score for each class. Precision measures the accuracy of positive predictions, while Recall measures the ability to find all positive instances.
*   **Feature Importance**: Finally, I visualized the top 10 features that contributed most to the model's decisions. Features like 'worst concave points' and 'worst radius' were found to be highly influential, which aligns with clinical knowledge regarding tumor diagnosis.

### 4. Conclusion
This implementation demonstrates how a relatively simple algorithm like a Decision Tree can achieve high accuracy and provide actionable insights in a critical domain like healthcare. By focusing on both performance and interpretability, this project showcases a well-rounded approach to solving classification problems in machine learning.
