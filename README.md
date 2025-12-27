## SVM Classification of Wheat Varieties

### Problem
This project applies Support Vector Machines (SVM) to classify wheat varieties based on physical kernel measurements.

### Data
- 210 wheat samples
- 7 numeric features describing kernel characteristics
- 3 balanced classes: Kama, Rosa, and Canadian

### Approach
- Standardized features using StandardScaler
- Built a baseline SVM with an RBF kernel
- Applied GridSearchCV for hyperparameter tuning
- Evaluated models using Macro F1-score, learning curves, and confusion matrices
- Applied SMOTE after the train-test split to avoid data leakage

### Evaluation
Model performance was assessed using:
- Accuracy
- Macro F1-score
- Confusion matrices
- Learning curves and cross-validation analysis

The baseline SVM demonstrated stronger generalization than the optimized model, as hyperparameter tuning reduced test performance.

### Key Learnings
- Hyperparameter tuning does not guarantee better generalization
- Macro F1-score is important for multi-class classification
- Simpler models can outperform more complex ones when properly evaluated

### Recommendation
The standard SVM model is preferred due to its stable performance and better generalization on unseen data.
