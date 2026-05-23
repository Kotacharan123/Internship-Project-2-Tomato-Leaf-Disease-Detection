# Tomato Leaf Disease Detection

## DAY 3: Image Preprocessing and Data Augmentation

### Project Description
This commit focuses on preprocessing the tomato leaf disease dataset and preparing the images for deep learning model training. Image preprocessing improves model performance by standardizing image size, normalizing pixel values, and applying augmentation techniques.

---

## Objectives
- Load tomato leaf images
- Resize all images to a fixed dimension
- Normalize image pixel values
- Convert images into NumPy arrays
- Split dataset into training, validation, and testing sets
- Apply data augmentation techniques
- Save preprocessed datasets

---

## Technologies Used
- Python
- OpenCV
- NumPy
- TensorFlow / Keras
- Scikit-learn

---

## Dataset Information

Dataset Used: PlantVillage Tomato Dataset

Disease Classes:
- Tomato Bacterial Spot
- Tomato Early Blight
- Tomato Late Blight
- Tomato Leaf Mold
- Tomato Septoria Leaf Spot
- Tomato Spider Mites
- Tomato Target Spot
- Tomato Mosaic Virus
- Tomato Yellow Leaf Curl Virus
- Tomato Healthy

---

## Work Completed in DAY 3
- Loaded tomato leaf images successfully
- Resized images to 224 × 224
- Converted images from BGR to RGB
- Normalized pixel values between 0 and 1
- Converted images and labels into NumPy arrays
- Split dataset into train, validation, and test sets
- Applied image augmentation techniques
- Saved preprocessed datasets as `.npy` files

---

## Data Augmentation Techniques
- Rotation
- Width Shift
- Height Shift
- Zoom
- Horizontal Flip
- Vertical Flip

---

## Dataset Split

- Training Images: 63
- Validation Images: 13
- Testing Images: 14

---

## Generated Files

```text
X_train.npy
X_val.npy
X_test.npy
y_train.npy
y_val.npy
y_test.npy
```

---

## Project Structure

Tomato-Leaf-Disease-Detection/
│
├── dataset/
│   └── tomato/
│
├── notebooks/
│   └── preprocessing.ipynb
│
├── src/
│   └── preprocessing.py
│
├── README.md
│
└── requirements.txt

---

## Installation

Install required libraries:

```bash
pip install tensorflow opencv-python numpy scikit-learn
```

---

## How to Run

Run the preprocessing file:

```bash
python preprocessing.py
```

---

## Output
- Preprocessed image dataset
- Augmented training data
- Saved NumPy dataset files

---

## Commit Message

```bash
Implemented image preprocessing and data augmentation pipeline
```

---

## Future Work
- Build CNN model architecture
- Train deep learning model
- Evaluate model accuracy
- Deploy disease prediction system