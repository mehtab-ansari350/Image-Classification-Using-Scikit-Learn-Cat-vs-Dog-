#  Image Classification Using Scikit-Learn (Cat vs Dog)

#  Project Overview

This project focuses on **Image Classification using Machine Learning** to classify images into:

-  Cat  
-  Dog  

The model uses **Scikit-Learn algorithms** to classify images after converting them into numerical format.

This project demonstrates:

- Image Loading  
- Image Preprocessing  
- Image Resizing  
- Feature Extraction  
- Model Training  
- Model Comparison  
- Hyperparameter Tuning  

---

#  Technologies Used

- Python  
- NumPy  
- Pandas  
- Scikit-Learn  
- Scikit-Image  
- PIL (Python Imaging Library)  
- Matplotlib  

---

#  Dataset

Dataset Used: **Cats vs Dogs Image Dataset**

Since dataset is large, it is not uploaded to GitHub.

You can download dataset from below link:

Dataset Link:  
https://www.kaggle.com/datasets/tongpython/cat-and-dog

After downloading, extract dataset and keep folder structure like:

```
Cats_and_Dogs_Dataset
│
├── Cat
│   ├── cat1.jpg
│   ├── cat2.jpg
│   ├── ...
│
├── Dog
│   ├── dog1.jpg
│   ├── dog2.jpg
│   ├── ...
```

---

#  Project Workflow

Image Dataset  
↓  
Load Images  
↓  
Resize Images (15x15)  
↓  
Flatten Images  
↓  
Create Labels  
↓  
Train Test Split  
↓  
Model Training  
↓  
Model Evaluation  
↓  
Model Comparison  

---

#  Image Preprocessing

Steps Performed:

- Load Images using **skimage**
- Resize images to **15 × 15**
- Convert image to **1D array**
- Store in dataset

Each image:

- Resize → 15x15  
- Flatten → 225 features  
- Store → Feature dataset  

---

#  Label Encoding

Labels assigned:

- Cat → 0  
- Dog → 1  

Two arrays created:

- Data → Image pixel values  
- Labels → Category labels  

---

#  Train Test Split

Dataset split into:

- 80% Training  
- 20% Testing  

Using:

```python
train_test_split(data, labels, test_size=0.2, random_state=42)
```

---

#  Feature Scaling

StandardScaler used:

- Normalize features  
- Improve model performance  

---

#  Machine Learning Models Used

## 1️ Logistic Regression

- Model Training  
- Prediction  
- Accuracy Evaluation  

---

## 2️ Decision Tree Classifier

- Model Training  
- Prediction  
- Accuracy Evaluation  

---

## 3️ Random Forest Classifier

- Model Training  
- Prediction  
- Accuracy Evaluation  

---

#  Hyperparameter Tuning

GridSearchCV used:

Parameters tuned:

- n_estimators  
- max_features  
- max_depth  
- criterion  

Best parameters selected automatically.

---

#  Model Evaluation

Models evaluated using:

- Accuracy Score  
- Model Comparison  

---

#  Model Comparison

Models Compared:

- Logistic Regression  
- Decision Tree  
- Random Forest  
- Tuned Random Forest  

Best model selected based on accuracy.

---

#  Project Structure

```
Image-Classification-Using-Scikit-Learn
│
├── image-classification-using-scikit-learn.ipynb
├── README.md
```

---

#  Results

The model successfully classifies:

- Cat Images  
- Dog Images  

Random Forest model provided best performance.

---

#  How to Run Project

## Step 1: Clone Repository

```
git clone https://github.com/mehtab-ansari350/Image-Classification-Using-Scikit-Learn.git
```

---

## Step 2: Install Requirements

```
pip install numpy pandas scikit-learn matplotlib pillow scikit-image
```

---

## Step 3: Download Dataset

Download dataset from:

https://www.kaggle.com/datasets/tongpython/cat-and-dog

Extract and place dataset folder inside project directory.

---

## Step 4: Run Notebook

```
jupyter notebook
```

---

# 📌 Requirements

- Python 3.8+
- Jupyter Notebook
- Required libraries

---

#  Future Improvements

- Deep Learning (CNN Model)
- More Classes
- Streamlit Deployment
- Model Optimization

---

#  Author
Mehtab Ansari

Machine Learning Project  
Image Classification Using Scikit-Learn  

---
