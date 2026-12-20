# -Human-Activity-Classification
Deep Learning-based classification of human activities into Standing and Walking with real-time video inference.

# Human Activity Classification Using CNN

Deep Learning-based classification of human activities into Standing and Walking with real-time video inference.

## Project Overview

This project uses Deep Learning to classify human activities into two categories:

- Standing (Static)
- Walking

A Convolutional Neural Network (CNN) is developed to classify human activities based on images. The trained model is then used for real-time prediction through a webcam using OpenCV.

## Objectives

- Develop a CNN model for human activity classification.
- Train and validate the model using Standing and Walking images.
- Evaluate model performance.
- Implement real-time webcam inference.

## Dataset Description

The dataset used in this project was obtained from **Roboflow – Human Activity Detection Dataset**.

The original dataset contained multiple human activity classes. For this project, only the following two classes were selected:

1. Standing (Static)
2. Walking

### Dataset Preparation

The selected Standing and Walking images were organized into separate training and testing directories.

### Dataset Structure

```text
dataset/
│
├── train/
│   ├── Standing/
│   └── Walking/
│
└── test/
    ├── Standing/
    └── Walking/
```

### Data Preprocessing

- Images were loaded from their respective class folders.
- Images were resized to the input dimensions required by the CNN model.
- Pixel values were normalized before model training.

### Dataset Split

- **Training set:** Used to train the CNN model.
- **Testing set:** Used to evaluate the trained model.

### Dataset Source and Access

- **Source:** Roboflow – Human Activity Detection Dataset.
- **Original Dataset Link:** [https://universe.roboflow.com/namratha-kj-abndj/human-activity-detection-zd8ig]

### Acknowledgement

Credit goes to the original dataset contributors on Roboflow. The dataset was used as the source for selecting the Standing and Walking activity classes.

## Technologies Used

- Python
- TensorFlow / Keras
- Convolutional Neural Network (CNN)
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn

## Project Structure

```text
Human-Activity-Classification/
│
├── Model_Training/
│   └── CNN_Model.ipynb
│
├── Webcam_Detection/
│   └── webcam_detection.py
│
├── models/
│   └── activity_model.keras
│
├── results/
│   ├── accuracy.png
│   ├── loss.png
│   └── confusion_matrix.png
│
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd Human-Activity-Classification
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the Dataset

Download the dataset using the Google Drive link provided above and organize it according to the dataset structure.

## Model Training

1. Open the CNN training notebook in Jupyter Notebook or Google Colab.
2. Load the training and testing datasets.
3. Perform image preprocessing.
4. Build and compile the CNN model.
5. Train the model using the training dataset.
6. Evaluate the model using the testing dataset.
7. Save the trained model for inference.

## Real-Time Webcam Inference

The trained CNN model is integrated with OpenCV for real-time activity classification.

Steps:

1. Load the saved CNN model.
2. Initialize the webcam using OpenCV.
3. Capture video frames.
4. Resize and preprocess each frame.
5. Pass the processed frame to the trained model.
6. Display the predicted activity on the webcam window.

The model predicts one of the following activities:

- Standing
- Walking

Press `q` to close the webcam window.

## Results and Evaluation

The model performance is evaluated using:

- Training and validation accuracy.
- Training and validation loss.
- Testing accuracy.
- Confusion matrix.

Visualizations and evaluation results will be included in the `results` directory.

## Real-Time Demonstration

A short demonstration video showing real-time Standing and Walking classification using the webcam is provided as part of the project submission.

## Acknowledgement

Thanks to the Roboflow dataset contributors for providing the human activity images used in this project.

