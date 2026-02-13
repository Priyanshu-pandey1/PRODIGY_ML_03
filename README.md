# PRODIGY_ML_03: Image Classification using Support Vector Machine (SVM)

## 📝 **Task Description**

This project was developed during my **Machine Learning Internship** at **Prodigy InfoTech**. The objective of **Task-03** was to build a **Support Vector Machine (SVM)** model to classify images of **cats and dogs**. This task explores the use of traditional supervised learning for computer vision, focusing on manual feature engineering and handling class imbalances in small datasets.

## 🚀 **Project Overview**

In this task, I implemented a robust image classification pipeline. Unlike basic models that might ignore minority classes, this implementation uses **Balanced Class Weights** and **Hyperparameter Tuning** to ensure the model learns to identify both cats and dogs. By utilizing an **RBF (Radial Basis Function) Kernel**, the model maps the pixel data into a higher-dimensional space to find the most effective separating hyperplane.



## 📊 **Dataset**

The project utilizes a subset of the **Cats vs. Dogs dataset**.
* **Training Images:** 275
* **Validation Images:** 70
* **Input Features:** 4,096 (64x64 flattened grayscale pixels)

## 🛠️ **Tech Stack & Workflow**

* **Language:** **Python**
* **Environment:** **Google Colab**
* **Libraries:** **OpenCV, Scikit-learn, NumPy**
* **Key Techniques:**
    * **Grayscale Conversion:** Simplified 3D color data into a 1D intensity channel to reduce computational load.
    * **Image Resizing:** Standardized all inputs to **64x64 pixels** for uniform feature vectors.
    * **Class Weight Balancing:** Used `class_weight='balanced'` to prevent the model from ignoring the "Cat" class.
    * **RBF Kernel:** Employed to capture non-linear relationships between pixel intensities.

## 📈 **Final Classification Results**

After optimizing the model with **C=15.0** and balanced weights, the classifier achieved a more distributive and honest performance:

| Metric | Score |
| :--- | :--- |
| **Final Accuracy** | **62.86%** |
| **Dog Recall** | **0.87** |
| **Cat Precision** | **0.40** |



### **Model Insights:**
By tuning the regularization parameter and balancing weights, the model successfully moved from a **0.00 recall** for cats to a functional state. While the overall accuracy reflects the limitations of using raw pixels for complex image data, the model demonstrates a clear ability to distinguish features of both classes rather than relying on a majority-class bias.

## 🧪 **Implementation Steps**

1.  **Data Preprocessing:** Unzipped and structured the dataset within the **Google Colab** `/content` directory.
2.  **Feature Engineering:** Processed raw images into normalized, flattened grayscale arrays using **OpenCV**.
3.  **Model Optimization:** Initialized the **SVC** with a high **C-value (15.0)** to strictly penalize misclassifications and improve the decision boundary.
4.  **Evaluation:** Analyzed performance using a **Classification Report** to verify that both classes were being predicted correctly.

---
---
* **Intern Name:** **Priyanshu Pandey**
* **Track:** **Machine Learning**
* **Company:** **Prodigy InfoTech**
* **Internship Month:** **February 2026**
