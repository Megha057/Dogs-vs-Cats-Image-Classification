# Dogs vs Cats Image Classification using SVM

## Project Overview
This project uses Machine Learning to classify images of cats and dogs using a Support Vector Machine (SVM) classifier.

## Dataset
- Total Images: 1,000
- Cat Images: 500
- Dog Images: 500
- Training Images: 800
- Testing Images: 200

## Technologies Used
- Python
- Google Colab
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Scikit-image

## Methodology
1. Load the Dogs vs Cats dataset.
2. Resize images to 64 × 64 pixels.
3. Convert images into grayscale.
4. Extract image features using Histogram of Oriented Gradients (HOG).
5. Split the dataset into training and testing sets.
6. Train an SVM classifier.
7. Evaluate the model using accuracy and a confusion matrix.
8. Test the model with a sample image.

## Model Performance
- Algorithm: Support Vector Machine (SVM)
- Kernel: RBF
- Accuracy: 71%

## Sample Prediction
The model successfully predicted a sample cat image as "Cat".

## Conclusion
This project demonstrates how traditional Machine Learning techniques, HOG feature extraction, and SVM can be used for image classification.
