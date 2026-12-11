# Natural Scene Image Classification Using OpenCV and Machine Learning

## 1. Project Overview

Natural Scene Image Classification is a Machine Learning project that automatically identifies and classifies images into different scene categories using image processing techniques and classification algorithms.

The main objective of this project is to develop an intelligent image classification system that can recognize different environments such as buildings, forests, glaciers, mountains, seas, and streets.

This project uses **OpenCV** for image preprocessing and feature extraction, along with Machine Learning algorithms such as **K-Nearest Neighbors (KNN)** and **Decision Tree** for classification.

The trained model can predict the category of a new image that has never been used during training.

## 2. Problem Statement

Manually identifying and organizing thousands of images into different categories is a time-consuming process.

To solve this problem, this project develops an automated image classification system that analyzes image features and predicts the correct scene category.

The system processes input images, extracts meaningful visual information, and uses trained Machine Learning models to classify them into predefined categories.

## 3. Project Objectives

- To understand image classification using Machine Learning.
- To collect and analyze a real-world image dataset.
- To perform image preprocessing using OpenCV.
- To extract meaningful image features using HOG and HSV colour histograms.
- To implement KNN and Decision Tree classification algorithms.
- To evaluate and compare model performance.
- To save and load the trained Machine Learning model.
- To deploy the model using a simple Gradio interface.
- To demonstrate predictions on new and unseen images.

## 4. Dataset Description

**Dataset Name:** Intel Image Classification Dataset

**Dataset Source:** [Kaggle – Intel Image Classification](https://www.kaggle.com/datasets/puneet6060/intel-image-classification)

The dataset contains natural scene images belonging to six different categories.

### Image Categories

| Category | Description |
|---|---|
| Buildings | Images of buildings and architecture |
| Forest | Images of forests and trees |
| Glacier | Images of glaciers and icy landscapes |
| Mountain | Images of mountains and hills |
| Sea | Images of seas and oceans |
| Street | Images of roads and streets |

The folder names are used as target labels during dataset preparation.

## 5. Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Jupyter Notebook | Development environment |
| OpenCV | Image processing and preprocessing |
| NumPy | Numerical operations |
| Pandas | Dataset organization and analysis |
| Matplotlib | Image and result visualization |
| Scikit-learn | Machine Learning algorithms and evaluation |
| Scikit-image | HOG feature extraction |
| Joblib | Saving and loading trained models |
| Gradio | Model deployment and user interface |

## 6. Complete Project Workflow

### Step 1: Problem Statement
Define the objective of automatically identifying natural scene images into six predefined categories.

### Step 2: Data Collection
Collect the Intel Image Classification dataset from Kaggle and organize the images according to their respective class folders.

### Step 3: Data Understanding
Explore the dataset structure, identify image files, understand the available categories, and count the number of images in each category.

A Pandas DataFrame is created with two important columns:
- `image_path` – Location of each image.
- `label` – Corresponding image category.

### Step 4: Separating X and Y
Separate the input and target variables.

- **X:** Contains image file paths.
- **Y:** Contains the corresponding category labels.

### Step 5: Train-Test Split
Divide the dataset into training and testing sets using an 80:20 ratio.

- 80% of the data is used for training.
- 20% of the data is used for testing.

Stratified splitting helps maintain the class distribution in both datasets.

### Step 6: Image Preprocessing Using OpenCV

Image preprocessing converts raw images into a consistent format suitable for feature extraction.

The following operations are performed:

1. Image Reading – Load images using OpenCV.
2. Resizing – Resize images to 64 × 64 pixels.
3. Colour Conversion – Convert images from BGR to RGB and HSV colour spaces.
4. Normalization – Scale pixel values between 0 and 1.
5. Image Preparation – Prepare images for feature extraction.

### Step 7: Feature Extraction

Feature extraction converts images into numerical representations that Machine Learning algorithms can understand.

Two techniques are used:

**HOG (Histogram of Oriented Gradients):**

HOG extracts information about edges, shapes, and gradient directions in an image. It helps identify important structural patterns.

**HSV Colour Histogram:**

HSV represents Hue, Saturation, and Value. Colour histograms capture the distribution of colours within an image.

Both feature representations are combined to create numerical feature vectors.

### Step 8: Feature Scaling and PCA

**StandardScaler:** Standardizes extracted features so that they have comparable scales.

**PCA (Principal Component Analysis):** Reduces the number of dimensions while retaining important information from the extracted features.

These steps help prepare the data for efficient model training.

### Step 9: Model Building

Two supervised Machine Learning classification algorithms are implemented.

**1. K-Nearest Neighbors (KNN)**

KNN classifies an image based on the nearest training examples. It compares the extracted features of a new image with existing training samples and predicts the category based on its nearest neighbours.

**2. Decision Tree Classifier**

Decision Tree uses a tree-like structure to make classification decisions. It learns patterns from the extracted features and predicts the category using a sequence of decision rules.

Both models are trained using the prepared training dataset.

### Step 10: Prediction

After training, both models are used to predict the categories of testing images.

The actual labels are compared with predicted labels to understand how correctly the models classify images.

### Step 11: Model Evaluation

Model performance is evaluated using the following metrics:

- Accuracy – Measures the percentage of correct predictions.
- Precision – Measures how many predicted positive class samples are correct for each category.
- Recall – Measures how many actual samples of each category are correctly identified.
- F1-score – Represents the balance between precision and recall.
- Confusion Matrix – Shows correct and incorrect predictions across all categories.

The performance of KNN and Decision Tree is compared, and the better-performing model is selected based on test performance.

### Step 12: Model Saving and Loading

The selected trained model and required preprocessing objects are saved using Joblib.

This allows the trained model to be reused without performing the entire training process again.

### Step 13: Model Deployment Using Gradio

Gradio is used to create a simple interactive interface.

Users can upload an image through the interface, and the trained model processes the image and displays its predicted scene category.

### Step 14: Model Monitoring

A basic prediction monitoring process is implemented to record model predictions.

The prediction log stores information such as:
- Image name.
- Predicted category.
- Model name.

These records can be analyzed to understand prediction patterns and monitor model usage.

## 7. Model Evaluation and Results

Both KNN and Decision Tree classifiers are evaluated using the testing dataset.

The following table can be completed using the actual results generated by executing the notebook.

| Algorithm | Accuracy |
|---|---|
| KNN Classifier | Add actual result |
| Decision Tree Classifier | Add actual result |
| Best Performing Model | Add selected model |

The model with the better test performance is selected for the final prediction and deployment.

## 8. New Image Prediction

The final system supports classification of new and unseen images.

When a user uploads an image:

1. The image is loaded using OpenCV.
2. The preprocessing steps are applied.
3. HOG and HSV features are extracted.
4. The saved scaler and PCA transformations are applied.
5. The selected trained model predicts the scene category.
6. The predicted category is displayed through the interface.

Possible prediction outputs include:

- Buildings
- Forest
- Glacier
- Mountain
- Sea
- Street

## 9. Project Outcome

This project demonstrates how computer vision and traditional Machine Learning algorithms can be combined to build an automated image classification system.

It provides practical experience in image preprocessing, feature extraction, feature scaling, dimensionality reduction, classification, model evaluation, model deployment, and prediction monitoring.

## 10. Conclusion

Natural Scene Image Classification demonstrates an end-to-end Machine Learning workflow using OpenCV and Python.

By implementing KNN and Decision Tree algorithms, the project compares different classification approaches for recognizing natural scene images.

The final trained model can classify new images through a Gradio interface, making the system interactive and easy to use.

This project provides a practical understanding of how image processing and Machine Learning techniques can be applied to real-world computer vision problems.

## 11. Future Enhancements

- Improve classification performance through hyperparameter tuning.
- Experiment with additional feature extraction techniques.
- Implement advanced deep learning models such as CNN.
- Develop a more advanced web-based image classification application.
- Add continuous performance monitoring using verified prediction labels.

---

**Project Title:** Natural Scene Image Classification Using OpenCV and Machine Learning

**Domain:** Machine Learning / Computer Vision

**Algorithms:** KNN and Decision Tree

**Development Environment:** Jupyter Notebook
