🩺 Drug Recommendation System using Machine Learning

📌 Project Overview

This project is a Machine Learning-based Drug Recommendation System that suggests suitable medicines based on 
patient details such as disease, age, gender, and severity.

The system uses two different algorithms:

🌳 Decision Tree (Rule-Based Approach)
📊 Naive Bayes (Probabilistic Approach)

It predicts the most appropriate drug and also shows probability-based recommendations.

🎯 Objectives
To build a system that recommends drugs based on symptoms
To compare rule-based and probabilistic models
To provide accurate and interpretable predictions
To simulate a basic healthcare decision-support system

🧠 Algorithms Used
1. Decision Tree Classifier 🌳
Type: Supervised Learning
Works like a flowchart using IF-THEN rules
Easy to interpret and visualize
Used to extract logical decision rules

3. Gaussian Naive Bayes 📊
Type: Probabilistic Algorithm
Based on Bayes Theorem
Predicts probabilities of each drug
Fast and efficient for classification tasks

📂 Dataset Description

The dataset contains the following features:

Feature	Description
disease	Type of illness
age	Patient age
gender	Male/Female
severity	LOW / NORMAL / HIGH
drug	Recommended medicine (Target)

⚙️ Technologies Used
Python 🐍
Pandas & NumPy
Scikit-learn
Matplotlib & Seaborn (optional visualization)

🔄 Project Workflow
Data Collection
Data Cleaning
Data Preprocessing (Encoding)
Feature Selection (X and y)
Train-Test Split
Model Training
Decision Tree
Naive Bayes
Model Evaluation
Prediction on New Data
Result Display

🚀 How to Run the Project

Step 1: Install Dependencies
pip install numpy pandas matplotlib seaborn scikit-learn

Step 2: Run the Script
python your_script_name.py

Step 3: Provide Input

Example:

Enter disease: diarrhea
Enter age: 25
Enter gender: female
Enter severity: HIGH

📊 Sample Output
Rule-Based Recommended Remedy: Drug A
Naive Bayes Recommended Remedy: Drug A

Top 3 Remedy Probabilities:
Drug A → 75%
Drug B → 15%
Drug C → 10%

✅ Features
Dual model prediction system
Handles categorical data using encoding
Provides both:
Direct recommendation
Probability-based suggestions
Accepts real-time user input
Extracts human-readable decision rules

👩‍💻 Author - Akanksha Tambe
