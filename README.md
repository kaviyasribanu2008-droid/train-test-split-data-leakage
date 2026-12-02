Train Test Split and Data Leakage

Objective

To understand proper train-test splitting and prevent data leakage.

Dataset

Iris Dataset

Tools Used

- Python
- Pandas
- Scikit-learn

Concepts Covered

- Train-Test Split
- Data Leakage
- Standard Scaling
- Scikit-learn Pipeline
- Model Evaluation

Learning

Scaling before splitting can cause data leakage because test data information is used during preprocessing.

Using a Pipeline ensures that scaling is fitted only on training data.

Conclusion

Learned proper data splitting and how to prevent data leakage using Scikit-learn Pipeline.
