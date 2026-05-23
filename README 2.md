# Tomato Leaf Disease Detection

## DAY 2: Exploratory Data Analysis (EDA)

### Project Description
This commit focuses on performing Exploratory Data Analysis (EDA) on the Tomato Leaf Disease dataset. The dataset was analyzed to understand the distribution of disease classes, image characteristics, and dataset balance before preprocessing and model training.

---

## Objectives
- Load tomato leaf dataset
- Analyze disease categories
- Count images in each class
- Visualize sample images
- Study image dimensions
- Check dataset imbalance

---

## Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib

---

## Dataset Information

Dataset Used: PlantVillage Tomato Dataset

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

## Work Completed in DAY 2
- Loaded dataset successfully
- Displayed all disease categories
- Counted total images in each class
- Plotted dataset distribution graph
- Visualized sample tomato leaf images
- Analyzed average image width and height
- Identified largest and smallest classes

---

## Project Structure

Tomato-Leaf-Disease-Detection/
│
├── dataset/
│   └── Tomato/
│
├── notebooks/
│   └── eda_analysis.ipynb
│
├── src/
│   └── eda.py
│
├── README.md
│
└── requirements.txt

---

## Installation

Install required libraries:

```bash
pip install opencv-python matplotlib numpy
```

---

## How to Run

Run the EDA file using:

```bash
python eda.py
```

---

## Outputs
- Disease class distribution graph
- Sample tomato leaf images
- Image dimension statistics
- Dataset imbalance information

---

## Commit Message

```bash
Performed EDA and visualization on tomato leaf dataset
```

---

## Future Work
- Apply image preprocessing
- Perform image augmentation
- Build CNN model
- Train and evaluate disease classification model