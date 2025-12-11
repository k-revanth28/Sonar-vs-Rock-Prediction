#  Rock vs Sonar Classification Project

This project explores how machine learning can be used to distinguish between **rocks** and **metal mines** using sonar signal data. The dataset contains 208 samples, each with 60 numerical features that represent energy patterns returned by sonar pulses. The goal is to train a model that can accurately decide whether a detected object is a harmless rock or a potentially dangerous mine.

This entire project was developed in **Google Colab**, making it simple to run, modify, and understand for anyone learning machine learning.

---

##  What This Project Does

- Loads and explores the Sonar dataset  
- Preprocesses and normalizes numerical feature values  
- Splits data into training and testing sets  
- Trains a classification model (Logistic Regression, SVM, or another ML classifier)  
- Evaluates model accuracy  
- Allows users to input their own sonar readings for prediction  

The goal is to give a clear view of how machine learning models can work with real-world numerical data.

---

##  Dataset Information

The dataset used is the **Sonar Mines vs. Rocks Dataset** from the UCI Machine Learning Repository.

- 208 samples  
- 60 continuous features per sample  
- Labels:  
  - **R** = Rock  
  - **M** = Mine

The dataset represents sonar echo patterns recorded from objects placed under water.

---

##  How to Run the Project

Since this project was built in **Google Colab**, running it is simple:

1. Open the `.ipynb` file in Google Colab  
2. Run each cell in order  
3. The notebook automatically loads the dataset (if provided or linked)  
4. Train the model and view the accuracy score  
5. Use the custom input section to test your own sonar readings  

No complicated installation is required—Colab handles the environment and dependencies.

---



