# Image Classification Using CNN

## Project Overview

This project focuses on classifying clothing images using a Convolutional Neural Network (CNN). The model is trained on the Fashion-MNIST dataset to identify different categories of clothing from grayscale images.

The project demonstrates how deep learning and CNNs can be used for image classification.

## Objective

To build and train a CNN model that can accurately classify clothing images into 10 different categories using the Fashion-MNIST dataset.

## Dataset Description

The project uses the **Fashion-MNIST dataset**, which contains:

- Total Images: 70,000
- Training Images: 60,000
- Testing Images: 10,000
- Image Size: 28 × 28 pixels
- Image Type: Grayscale
- Number of Classes: 10

### Clothing Categories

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

The following steps were performed in this project:

1. Imported the required Python libraries.
2. Loaded the Fashion-MNIST dataset.
3. Explored and visualized sample images.
4. Normalized pixel values between 0 and 1.
5. Reshaped images for CNN input.
6. Built a Convolutional Neural Network model.
7. Trained the model in two stages.
8. Evaluated the model using test data.
9. Generated a classification report and confusion matrix.
10. Visualized sample predictions.
11. Saved and reloaded the trained model.

## CNN Model Architecture

The CNN model consists of the following layers:

| Layer | Configuration |
|---|---|
| Input Layer | 28 × 28 × 1 |
| Conv2D | 32 filters, 3 × 3, ReLU |
| MaxPooling2D | 2 × 2 |
| Conv2D | 64 filters, 3 × 3, ReLU |
| MaxPooling2D | 2 × 2 |
| Flatten | Converts feature maps into a 1D vector |
| Dense | 128 neurons, ReLU |
| Dropout | 0.3 |
| Output Layer | 10 neurons, Softmax |

**Total Trainable Parameters:** 225,034

## Training Configuration

The CNN model was trained in two stages.

### Stage 1: Initial Training

- Epochs: 10
- Batch Size: 64
- Validation Split: 10%

### Stage 2: Additional Training

- Epochs: 5
- Batch Size: 128
- Validation Split: 10%

### Model Configuration

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Activation Function: ReLU and Softmax

## Model Performance

The initial model evaluation reported the following results:

| Metric | Result |
|---|---:|
| Test Accuracy | 89.00% |
| Test Loss | 0.2934 |

The saved model was also reloaded and evaluated, achieving **89.00% test accuracy**.

## Visualizations

### 1. Training History

Displays training and validation accuracy and loss across epochs.

![Training History](https://github.com/aayusha-j/Image-Classification-Using-CNN/raw/main/training_history.png)

### 2. Confusion Matrix

Shows the comparison between actual and predicted clothing categories.

![Confusion Matrix](https://github.com/aayusha-j/Image-Classification-Using-CNN/raw/main/confusion_matrix.png)

### 3. Sample Predictions

Displays sample test images with their predicted clothing categories. Green indicates correct predictions, while red indicates incorrect predictions.

![Sample Predictions](https://github.com/aayusha-j/Image-Classification-Using-CNN/raw/main/sample_predictions.png)
## Project Files

| File Name | Description |
|---|---|
| `Task_4_Image_Classification.ipynb` | Jupyter Notebook containing the complete implementation |
| `fashion_mnist_cnn_model.keras` | Saved trained CNN model |
| `training_history.png` | Training and validation accuracy and loss graph |
| `confusion_matrix.png` | Confusion matrix visualization |
| `sample_predictions.png` | Sample image predictions |
| `README.md` | Project documentation |

## Conclusion

This project successfully demonstrates the use of Convolutional Neural Networks for clothing image classification using the Fashion-MNIST dataset.

The trained CNN model achieved 89% test accuracy and was successfully saved and reloaded. The project helped in understanding image preprocessing, CNN architecture, model training, evaluation, and prediction.

## Future Improvements

- Increase model accuracy through hyperparameter tuning.
- Experiment with different CNN architectures.
- Train the model for more epochs.
- Use data augmentation to improve model performance.

## Author

**Aayusha Jagtap**

GitHub: [aayusha-j](https://github.com/aayusha-j)
