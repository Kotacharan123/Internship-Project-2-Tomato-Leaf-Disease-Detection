# Tomato Leaf Disease Detection

## DAY 1: Project Setup and Dataset Collection

### Project Description
The Tomato Leaf Disease Detection project is developed to identify diseases present in tomato leaves using Deep Learning techniques. The project uses the PlantVillage dataset, which contains images of healthy and diseased tomato leaves.

This commit focuses on setting up the project environment, collecting the dataset, and understanding the dataset structure.

---

## Objectives
- Set up the project environment
- Download and organize tomato leaf dataset
- Load dataset using Python
- Display disease categories
- Count total images in each class
- Visualize sample tomato leaf images

---

## Dataset Information

Dataset Name: PlantVillage Tomato Dataset

Disease Classes:
- Tomato Healthy
- Tomato Early Blight
- Tomato Late Blight
- Tomato Leaf Mold
- Tomato Septoria Leaf Spot
- Tomato Yellow Leaf Curl Virus
- Tomato Mosaic Virus
- Tomato Spider Mites
- Tomato Target Spot
- Tomato Bacterial Spot

---

## Technologies Used
- Python
- TensorFlow
- Matplotlib
- OpenCV
- NumPy

---

## Project Structure

Tomato-Leaf-Disease-Detection/
│
├── dataset/
│   └── Tomato/
│
├── notebooks/
│   └── dataset_setup.ipynb
│
├── src/
│   └── dataset_setup.py
│
├── README.md
│
└── requirements.txt

---

## Installation

Install the required libraries using:

```bash
pip install tensorflow matplotlib opencv-python numpy
```

---

## How to Run

Run the Python file using:

```bash
python dataset_setup.py
```

---

## Features Implemented in DAY 1
- Project initialization
- Dataset loading
- Class identification
- Image counting
- Sample image visualization

---

## Expected Output
- Displays TensorFlow version
- Shows all tomato disease categories
- Displays total number of images
- Visualizes sample tomato leaf images

---

## Commit Message

```bash
Initial project setup and tomato leaf dataset collection
```

---

## Future Work
- Perform Exploratory Data Analysis (EDA)
- Apply image preprocessing
- Build CNN model for disease classification
- Train and evaluate the model
```