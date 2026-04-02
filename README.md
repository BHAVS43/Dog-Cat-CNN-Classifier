# Dog vs Cat Image Classification using CNN

## Overview
This project implements a Convolutional Neural Network (CNN) to classify images of dogs and cats. The model is trained on the Kaggle Dogs vs Cats dataset and achieves around 97% validation accuracy.

## Model Architecture
- Conv2D
- MaxPooling
- Conv2D
- MaxPooling
- Flatten
- Dense (128)
- Output (Sigmoid)

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- OpenCV

## Results

The CNN model achieved the following performance:

- Training Accuracy: 99.96%
- Validation Accuracy: 97.56%
- Training Loss: 0.002454
- Validation Loss: 0.102678

The confusion matrix and prediction results are shown in the results folder.

## Conclusion
The Convolutional Neural Network (CNN) model successfully classifies dog and cat images with high accuracy. The model performs well on unseen data and achieves a validation accuracy of 97.56%.

## How to Run
1. Install dependencies:
   pip install -r requirements.txt
2. Open Jupyter Notebook:
   DogVsCat Classifier.ipynb
3. Run all cells.

## Output
The model predicts whether the input image is Dog or Cat.