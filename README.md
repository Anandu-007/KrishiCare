# 🌱 KrishiCare — Smart Agricultural Management System

KrishiCare is an **AI-enabled agricultural management system** designed to support farmers by providing tools for **crop management, plant disease detection, agricultural information, and agricultural product management**.

The system aims to combine software technology and artificial intelligence to help farmers make better decisions, improve productivity, and reduce agricultural losses.

---

## 📌 Project Overview

Agriculture plays an important role in the economy, but farmers face several challenges such as crop diseases, limited access to agricultural information, inefficient resource utilization, and difficulties in accessing markets.

**KrishiCare** was developed to provide a centralized digital platform that can assist farmers in managing agricultural activities and accessing useful agricultural services.

The system combines a web-based agricultural management platform with **AI-based plant disease detection** to provide practical support to farmers.

---

## ✨ Key Features

### 🌾 Crop Management

* Manage crop-related information.
* Maintain agricultural records.
* Provide farmers with relevant crop information.
* Support better organization of farming activities.

### 🦠 AI-Based Plant Disease Detection

* Upload an image of a plant or affected leaf.
* Analyze the image using an AI/ML model.
* Identify possible plant diseases.
* Provide information that can help farmers take appropriate action.

### 🛒 Agricultural Marketplace

* Provide a platform for agricultural products.
* Connect farmers with potential buyers.
* Support agricultural product management and transactions.
* Help improve farmers' access to the market.

### 👨‍🌾 Farmer Support

* Provide useful agricultural information.
* Help farmers access relevant crop-related resources.
* Centralize agricultural services in one platform.

### 📊 Agricultural Data Management

* Store and manage agricultural information.
* Maintain structured records for future analysis.
* Provide a foundation for expanding the system with advanced analytics.

---

## 🛠️ Technologies Used

| Technology                | Purpose                                   |
| ------------------------- | ----------------------------------------- |
| **Python**                | Backend development and AI/ML integration |
| **Django**                | Web application framework                 |
| **TensorFlow**            | Machine learning model development        |
| **Keras**                 | Deep learning model implementation        |
| **OpenCV**                | Image processing                          |
| **SQLite / MySQL**        | Database management                       |
| **HTML, CSS, JavaScript** | Frontend development                      |

---

## 🏗️ System Architecture

The system follows a web-based architecture consisting of:

```text
                    ┌─────────────────────┐
                    │       User          │
                    │      / Farmer       │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    Web Interface    │
                    │   HTML/CSS/JS        │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │       Django        │
                    │      Backend        │
                    └──────┬───────┬──────┘
                           │       │
                 ┌─────────┘       └──────────┐
                 ▼                            ▼
        ┌─────────────────┐          ┌─────────────────┐
        │    Database     │          │   AI/ML Model   │
        │ SQLite / MySQL  │          │ TensorFlow/Keras│
        └─────────────────┘          └────────┬────────┘
                                               │
                                               ▼
                                      ┌─────────────────┐
                                      │ Disease Detection│
                                      └─────────────────┘
```

---

## 🤖 AI-Based Disease Detection

One of the major components of KrishiCare is its plant disease detection functionality.

The general workflow is:

```text
Plant Image
     │
     ▼
Image Upload
     │
     ▼
Image Preprocessing
     │
     ▼
AI/ML Model
     │
     ▼
Disease Prediction
     │
     ▼
Result Displayed to User
```

The system uses **OpenCV** for image processing and **TensorFlow/Keras** for developing and running the machine learning model.

---

## 📂 Project Structure

```text
KrishiCare/
│
├── manage.py
├── requirements.txt
│
├── project/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── app/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   └── templates/
│
├── static/
│
├── media/
│
├── ml_model/
│   └── disease_detection_model/
│
└── README.md
```

> The exact structure may vary depending on the version of the project.

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/KrishiCare.git
cd KrishiCare
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

On Linux/macOS:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Create an Admin Account

```bash
python manage.py createsuperuser
```

Follow the instructions in the terminal.

### 6. Start the Development Server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

---

## 🔮 Future Enhancements

KrishiCare can be further expanded with the following functionalities:

### 1. IoT-Based Agricultural Monitoring

Integration of soil moisture sensors, weather monitoring devices, and smart irrigation systems can provide real-time agricultural data.

### 2. Dedicated Mobile Application

A mobile application can allow farmers to manage crops, monitor market prices, request assistance, and receive notifications directly from their smartphones.

### 3. Advanced AI and Machine Learning

More advanced AI/ML models can be introduced for crop yield prediction, risk identification, disease prediction, and cultivation recommendations.

### 4. Blockchain-Based Supply Chain

Blockchain technology can be integrated to provide secure and transparent agricultural transactions with improved product traceability.

### 5. Advanced Agricultural Analytics

Data analytics can be introduced to analyze crop performance, market trends, weather conditions, and resource utilization.

### 6. Scalable Smart Agriculture Platform

The system can be expanded to support more users, larger datasets, additional crops, and integration with emerging agricultural technologies.

---

## 🎯 Objectives

* Provide farmers with a centralized agricultural management platform.
* Assist in identifying plant diseases using AI.
* Improve access to agricultural information.
* Support agricultural product management.
* Reduce potential crop losses through early disease identification.
* Create a foundation for integrating modern agricultural technologies.

---

## 🚀 Future Vision

The long-term goal of KrishiCare is to evolve from a basic agricultural management application into a **smart agriculture platform** that combines:

```text
AI/ML
  +
IoT
  +
Data Analytics
  +
Mobile Technology
  +
Blockchain
  =
Smart Agricultural Ecosystem
```

This can enable more data-driven decision-making, efficient resource utilization, improved supply-chain transparency, and better support for farmers.

---

## 👨‍💻 Developer

**Anandu**

BCA — Computer Applications

---

## 📜 License

This project was developed as an academic project for educational and research purposes.
