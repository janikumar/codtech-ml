# TASK 2: SENTIMENT ANALYSIS ON MOVIE REVIEWS USING NLP

*COMPANY* : CODTECH IT SOLUTIONS
*NAME* : JANI KUMAR
*INTERN ID* : CTIS5570
*DOMAIN* : MACHINE LEARNING
*DURATION* : 6 WEEKS
*INTERNSHIP PERIOD* : 09 February 2026 - 23 March 2026
*MENTOR* : Neela Santhosh Kumar

## PROJECT DESCRIPTION

The primary goal of this project is to develop a Natural Language Processing (NLP) model capable of performing sentiment analysis on text data. Sentiment analysis, also known as opinion mining, is a crucial field in machine learning that helps businesses and organizations understand public opinion, customer feedback, and brand reputation by automatically classifying text as positive, negative, or neutral. For this task, I utilized the **IMDb Movie Reviews Dataset** from the NLTK corpus, which provides a rich set of labeled movie reviews for training and testing classification models.

### 1. The Importance of Sentiment Analysis
In today's digital age, enormous amounts of unstructured text data are generated every second on social media, review platforms, and forums. Manually analyzing this data is impossible. Machine learning models like the one developed in this project allow for the automated extraction of sentiment, enabling data-driven decision-making. In the context of movies, sentiment analysis helps studios and streaming platforms understand audience reception, which can influence future production and marketing strategies.

### 2. NLP Pipeline and Preprocessing
Text data cannot be fed directly into machine learning algorithms; it must be converted into a numerical format. This project follows a structured NLP pipeline:
*   **Data Ingestion**: Loading 2,000 movie reviews labeled as 'pos' or 'neg'.
*   **Text Cleaning**: This is a critical step to reduce noise. I implemented a cleaning function that converts all text to lowercase and removes non-alphabetic characters (like punctuation and numbers). 
*   **Stopword Removal**: Common English words like "the," "is," and "and" often do not carry significant sentiment. Removing these words helps the model focus on the more meaningful terms that actually drive sentiment classification.
*   **Tokenization**: Breaking down the cleaned text into individual words or tokens for further analysis.

### 3. Feature Engineering: TF-IDF
To represent the text numerically, I used **TF-IDF (Term Frequency-Inverse Document Frequency)** vectorization. TF-IDF is superior to simple word counting because it not only considers how often a word appears in a specific document but also how unique it is across the entire dataset. This helps in penalizing very common words and boosting the weight of words that are more characteristic of a particular sentiment. I limited the feature space to the top 5,000 most important terms to ensure computational efficiency.

### 4. Modeling and Evaluation
For the classification task, I chose **Logistic Regression**, a robust and widely used algorithm for binary text classification. Logistic Regression works exceptionally well with high-dimensional sparse data, which is typical of TF-IDF output.
*   **Training**: The model was trained on 80% of the data.
*   **Evaluation**: The model was tested on the remaining 20%. I visualized the results using a **Confusion Matrix Heatmap**, which shows the accuracy of positive and negative predictions.
*   **Results**: A detailed **Classification Report** was generated, providing metrics such as Precision, Recall, and F1-score. These metrics confirm that the model is effective at distinguishing between positive and negative reviews.
*   **Inference**: I also implemented a custom prediction function that allows users to input any movie-related text and receive an immediate sentiment classification.

### 5. Conclusion
This project successfully demonstrates the complete lifecycle of an NLP sentiment analysis task. By combining effective text preprocessing with TF-IDF vectorization and Logistic Regression, we built a model that is both simple to understand and highly effective at interpreting human sentiment in text.
