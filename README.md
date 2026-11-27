# Image Classification Using CNN

## Project Overview

This project focuses on building an Image Classification model using a Convolutional Neural Network (CNN) to identify different categories of clothing images from the Fashion-MNIST dataset.

The model is developed using TensorFlow and Keras. It learns patterns and features from images and predicts the correct clothing category.

## Objective

The main objective is to develop a deep learning model that can automatically classify clothing images into 10 different categories using CNN.

## Dataset

**Dataset:** Fashion-MNIST

Fashion-MNIST contains 70,000 grayscale images of clothing items.

- Training images: 60,000
- Testing images: 10,000
- Image size: 28 × 28 pixels
- Number of classes: 10

### Classes

1. T-shirt/Top
2. Trouser
3. Pullover
4. Dress
5. Coat
6. Sandal
7. Shirt
8. Sneaker
9. Bag
10. Ankle Boot

## Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Methodology

The project follows these steps:

1. Import the required Python libraries.
2. Load the Fashion-MNIST dataset.
3. Explore and visualize sample images.
4. Normalize pixel values between 0 and 1.
5. Reshape images to include the channel dimension.
6. Build a CNN model.
7. Train the model using training data.
8. Evaluate model performance using test data.
9. Generate a classification report and confusion matrix.
10. Visualize sample predictions.
11. Save and reload the trained model.

## CNN Model Architecture

The CNN model consists of the following layers:

| Layer | Description |
|---|---|
| Input Layer | Accepts 28 × 28 grayscale images |
| Conv2D | 32 filters with ReLU activation |
| MaxPooling2D | Reduces image dimensions |
| Conv2D | 64 filters with ReLU activation |
| MaxPooling2D | Further reduces dimensions |
| Flatten | Converts feature maps into a 1D vector |
| Dense | 128 neurons with ReLU activation |
| Dropout | Reduces overfitting |
| Output Layer | 10 neurons with Softmax activation |

**Optimizer:** Adam  
**Loss Function:** Sparse Categorical Crossentropy  
**Epochs:** 5  
**Batch Size:** 128

## Model Performance

The model achieved the following results on the test dataset:

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 89.00% |
| Test Loss | 0.2934 |

The model successfully learned to identify different clothing categories and achieved 89% accuracy on unseen test images.

## Visualizations

### 1. Training History

Displays training and validation accuracy and loss across epochs.

![Training History](training_history.png)

### 2. Confusion Matrix

Shows the comparison between actual and predicted clothing categories.

![Confusion Matrix](confusion_matrix.png)

### 3. Sample Predictions

Displays sample test images with their predicted clothing categories. Green indicates correct predictions, while red indicates incorrect predictions.

![Sample Predictions](sample_predictions.png)

## Project Files

| File Name | Description |
|---|---|
| `Task_4_Image_Classification.ipynb` | Complete project source code |
| `fashion_mnist_cnn_model.keras` | Saved trained CNN model |
| `training_history.png` | Training and validation graphs |
| `confusion_matrix.png` | Confusion matrix visualization |
| `sample_predictions.png` | Sample model predictions |
| `README.md` | Project documentation |

## Conclusion

In this project, a Convolutional Neural Network was successfully developed to classify clothing images using the Fashion-MNIST dataset.

The model achieved **89% test accuracy**, demonstrating the effectiveness of CNNs in image classification tasks.

This project provided practical experience in deep learning, image preprocessing, CNN architecture, model training, evaluation, and visualization.

## Future Improvements

- Experiment with deeper CNN architectures.
- Apply data augmentation to improve generalization.
- Tune hyperparameters to improve accuracy.
- Test the model on additional image datasets.

## Author

**Aayusha Jagtap**

GitHub: [aayusha-j](https://github.com/aayusha-j)
