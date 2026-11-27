# AI-Based Early Detection of Dengue Using CBC Data

## 📌 Project Overview

The **AI-Based Early Detection of Dengue Using CBC Data** is a web-based application developed using Django and Python. It helps identify the possibility of dengue infection using patient symptoms and Complete Blood Count (CBC) parameters.

The system processes patient information and blood test data to generate a prediction using machine learning techniques. It provides a user-friendly interface for patient information management, symptom checking, CBC-based prediction, and accessing results.

This project was developed to explore the application of machine learning in healthcare and to support early identification of possible dengue cases.

---

## 🎯 Objectives

- To identify the possibility of dengue infection using symptoms and CBC data.
- To apply machine learning techniques to healthcare-related data.
- To develop a user-friendly web application for patient information management.
- To analyse blood parameters that are relevant to dengue assessment.
- To support early screening and medical decision-making.

---

## ✨ Features

- User Registration and Login
- Patient Information Management
- Symptom-Based Checking
- CBC-Based Dengue Prediction
- Machine Learning Model Integration
- Patient Data Processing and Analysis
- Doctor/User Dashboard
- Admin Management
- Database Integration
- Prediction Result Display

---

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Python
- Django Framework

### Database
- SQLite

### Machine Learning & Data Processing
- Pandas
- NumPy
- Scikit-learn
- CSV Dataset

---

## 🧠 Machine Learning

The project uses patient-related data and CBC parameters to analyse patterns associated with dengue prediction.

The dataset contains approximately **320 records and 14 hematological attributes**.

The machine learning process includes:

- Dataset collection
- Data preprocessing
- Feature selection
- Model training
- Model evaluation
- Prediction generation

Machine learning algorithms explored in the project include Logistic Regression, Random Forest, and Support Vector Machine (SVM), depending on the implemented model files.

The trained model is used by the application to generate predictions based on the patient data provided.

---

## 🩸 CBC Parameters

The system works with hematological parameters such as:

- White Blood Cell (WBC) Count
- Red Blood Cell (RBC) Count
- Hemoglobin
- Hematocrit
- Platelet Count
- Mean Corpuscular Volume (MCV)
- Mean Corpuscular Hemoglobin (MCH)
- Mean Corpuscular Hemoglobin Concentration (MCHC)
- Red Cell Distribution Width (RDW)

These parameters are used as input features for the prediction process.

---

## 📂 Project Modules

### 1. User Module
- User registration and login
- Enter patient information
- Provide symptoms
- Submit CBC values
- View prediction results

### 2. Doctor Module
- Access patient-related information
- Review submitted data
- View prediction details

### 3. Prediction Module
- Process patient input
- Analyse symptoms and CBC parameters
- Apply the trained machine learning model
- Generate dengue prediction results

### 4. Admin Module
- Manage application information
- Monitor users and system activities
- Access administrative functions

---

## 🏗️ Project Architecture

The application follows a web-based architecture:

1. **Frontend:** Collects patient information, symptoms, and CBC values.
2. **Backend:** Django handles requests and application logic.
3. **Database:** SQLite stores application and patient-related information.
4. **Machine Learning:** Processes the input data and generates predictions.
5. **Result:** The prediction is displayed through the web application.

---

## 📁 Project Structure

```text
Dengue_Detection/
│
├── manage.py
├── db.sqlite3
├── templates/
├── static/
├── ml_models/
├── users/
├── doctors/
├── patients/
├── prediction/
├── datasets/
│
└── requirements.txt
```

*Note: The folder structure may vary depending on the project version.*

---

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/sushmaswaraj-414/Dengue-Detection-copy.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Dengue_detection
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Apply Database Migrations

```bash
python manage.py migrate
```

### Step 5: Start the Django Server

```bash
python manage.py runserver
```

### Step 6: Open the Application

Open the following URL in your browser:

```text
http://127.0.0.1:8000/
```

---


## 📸 Screenshots

### Application Overview
![Project Overview](Screenshots/front.jpeg)

### Login Page
![Login Page](Screenshots/LoginPage.jpeg)

### Registration Page
![Registration Page](Screenshots/RegisterPage.jpeg)

### Home Page
![Home Page](Screenshots/Home.jpeg)

### Symptom Checker
![Symptom Checker](Screenshots/symtom.jpeg)

### Symptom Checker Output
![Symptom Checker Output](Screenshots/symtomOutput.jpeg)

### CBC Prediction
![CBC Prediction Page](Screenshots/cbc.jpeg)

### CBC Prediction Output
![CBC Prediction Output](Screenshots/prediction.jpeg)

### Prediction Result
![Prediction Result](Screenshots/prediction.jpeg)

### Admin Dashboard
![Admin Dashboard](Screenshots/Home.jpeg)

### Report Page
![Report Page](Screenshots/Report.jpeg)

## 🔮 Future Enhancements

- Improve prediction accuracy using additional datasets.
- Explore advanced machine learning and deep learning techniques.
- Deploy the application to a cloud platform.
- Integrate email notifications.
- Develop a mobile application.
- Integrate with hospital management systems.

---

## ⚠️ Disclaimer

This project is developed for academic and educational purposes. The prediction results are not a substitute for professional medical diagnosis, laboratory testing, or consultation with qualified healthcare professionals.

---

## 👩‍💻 Developed As

Final-Year Academic Project

**Project Title:** AI-Based Early Detection of Dengue Using CBC Data

**Domain:** Healthcare | Machine Learning | Web Development

---

⭐ If you find this project useful, feel free to explore the repository.

