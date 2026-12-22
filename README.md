# semiconductor-wafer-defect-classification
ML-Based Semiconductor Wafer Defect Classification Dashboard
# Machine Learning-Based Semiconductor Wafer Defect Classification and Identification

## Project Overview
This project focuses on identifying and classifying semiconductor wafer defects using Machine Learning techniques.

A Random Forest classifier is used to classify wafer map images into nine defect categories.

## Defect Categories
- Center
- Donut
- Edge-Loc
- Edge-Ring
- Loc
- Near-full
- Random
- Scratch
- none

## Technologies Used
- Python
- NumPy
- Pandas
- OpenCV
- Matplotlib
- Seaborn
- Scikit-learn
- HOG Feature Extraction

## Machine Learning Algorithms
1. Decision Tree
2. Random Forest
3. K-Nearest Neighbors
4. Naive Bayes

## Dataset
WM-811K Augmented & Preprocessed Dataset.

## Experimental Results

| Model | Validation Accuracy |
|---|---:|
| Decision Tree | 34.44% |
| Random Forest | 46.67% |
| KNN | 22.22% |
| Naive Bayes | 31.11% |

Random Forest Test Accuracy: **53.33%**

*Note: These results were obtained using a subset of the dataset: 50 training, 10 validation and 10 test images per class.*

## Features
- Wafer defect classification
- Image preprocessing
- Machine Learning model comparison
- Prediction visualization
- Interactive dashboard

## Future Improvements
- Train using larger dataset samples.
- Improve classification accuracy.
- Explore deep learning approaches.
- Improve classification of weaker defect classes.

## Author
M. Vishagan

## Project Status
Initial ML implementation and dashboard completed.
