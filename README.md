# Image Classification Using CNN

## Project Overview
This project uses a Convolutional Neural Network (CNN) to classify clothing images from the Fashion-MNIST dataset into 10 different categories.

## Objective
To develop a deep learning model that can recognize and classify different types of clothing using image data.

## Dataset
Fashion-MNIST dataset:
- 60,000 training images
- 10,000 testing images
- Image size: 28 × 28 pixels
- Grayscale images
- 10 clothing categories

### Categories
1. T-shirt/top
2. Trouser
3. Pullover
4. Dress
5. Coat
6. Sandal
7. Shirt
8. Sneaker
9. Bag
10. Ankle boot

## Technologies Used
- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Methodology
1. Loaded the Fashion-MNIST dataset.
2. Visualized sample clothing images.
3. Normalized image pixel values.
4. Built a CNN model.
5. Trained the model for 5 epochs.
6. Evaluated model performance.
7. Generated predictions and a confusion matrix.
8. Saved the trained model.

## CNN Architecture
- Convolutional Layer (32 filters)
- Max Pooling Layer
- Convolutional Layer (64 filters)
- Max Pooling Layer
- Flatten Layer
- Dense Layer (128 neurons)
- Dropout Layer (0.3)
- Output Layer (10 neurons)

## Model Performance

| Metric | Result |
|---|---:|
| Test Accuracy | 89.00% |
| Test Loss | 0.2934 |
| Training Epochs | 5 |

The model achieved 89% accuracy on the test dataset.

## Visualizations

### Training Performance
![Training History](training_history.png)

### Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

### Sample Predictions
![Sample Predictions](sample_predictions.png)

## Project Files
- `Task_4_Image_Classification.ipynb`: Complete project implementation.
- `fashion_mnist_cnn_model.keras`: Trained CNN model.
- `training_history.png`: Training and validation graphs.
- `confusion_matrix.png`: Classification performance.
- `sample_predictions.png`: Sample model predictions.

## Conclusion
This project demonstrates the application of Convolutional Neural Networks in image classification. The model successfully learned visual patterns from clothing images and achieved 89% test accuracy.

## Future Improvements
- Experiment with deeper CNN architectures.
- Apply data augmentation.
- Improve model accuracy.
- Explore different optimization techniques.

## Author
Aayusha Jagtap
