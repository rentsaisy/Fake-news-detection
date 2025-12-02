# Fake News Detection

A machine learning project to classify news articles as fake or true using natural language processing techniques.

## Overview

This project uses machine learning to build a binary classifier that distinguishes between fake and true news articles. The model is trained on a large dataset of news articles and uses text processing and classification algorithms to make predictions.

## Dataset

The project uses two datasets:
- **Fake.csv**: Contains fake news articles
- **True.csv**: Contains true news articles

Each dataset includes the following columns:
- `title`: Article title
- `text`: Article content (main feature used for classification)
- `subject`: Article subject/category
- `date`: Publication date

### Data Preparation

- Fake articles are labeled with class `0`
- True articles are labeled with class `1`
- 10 articles from each dataset are reserved for manual testing
- The remaining data is combined, shuffled, and used for model training and evaluation
- Data is split into 75% training and 25% testing sets

## Features

### Text Preprocessing

The project includes a `wordopt()` function that performs comprehensive text cleaning:
- Convert text to lowercase
- Remove text within brackets
- Remove URLs (http, https, www)
- Remove HTML tags
- Remove punctuation
- Remove newline characters
- Remove digits and special characters

### Libraries Used

- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **scikit-learn**: Machine learning algorithms and metrics
- **matplotlib**: Data visualization
- **seaborn**: Statistical data visualization
- **regex (re)**: Text pattern matching and cleaning

## Project Structure

```
Fake news detection/
├── Fake news detection.ipynb    # Main Jupyter notebook with full analysis
├── Fake.csv                      # Fake news dataset
├── True.csv                      # True news dataset
└── README.md                     # This file
```

## Workflow

1. **Data Loading**: Import fake and true news datasets
2. **Data Labeling**: Add class labels (0 for fake, 1 for true)
3. **Test Set Separation**: Reserve 10 articles from each dataset for manual testing
4. **Data Merging**: Combine fake and true datasets
5. **Feature Engineering**: Keep only the 'text' column for classification
6. **Data Cleaning**: Apply text preprocessing to clean the text data
7. **Data Shuffling**: Randomize the order of samples
8. **Train-Test Split**: Split data into 75% training and 25% testing sets
9. **Model Training**: Train classification model on the training set
10. **Evaluation**: Evaluate model performance using accuracy and classification reports

## Running the Project

1. Ensure all dependencies are installed:
   ```
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```

2. Open `Fake news detection.ipynb` in Jupyter Notebook or JupyterLab

3. Run the cells in sequence to:
   - Load and explore the data
   - Preprocess the text
   - Train the classification model
   - Evaluate model performance
   - Make predictions on manual test data

## Model Evaluation

The model is evaluated using:
- **Accuracy Score**: Overall classification accuracy
- **Classification Report**: Precision, recall, and F1-score for each class

## Expected Output

The model provides:
- Training and testing accuracy metrics
- Detailed classification reports showing performance per class
- Predictions on manually reserved test articles

## Notes

- The large datasets (Fake.csv and True.csv) should be pre-downloaded
- The notebook uses a 75-25 train-test split
- Manual testing data is kept separate from the training pipeline
- Text preprocessing is crucial for model performance

## Author

Created for fake news detection research and classification

## License

This project is open source and available for educational purposes.
