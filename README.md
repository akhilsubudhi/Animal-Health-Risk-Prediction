Animal Health Prediction System

A Machine Learning–powered Animal Disease Prediction Web Application built using Flask, trained on animal health datasets, and deployed with an interactive frontend.

This system predicts possible diseases based on symptoms and provides an easy-to-use interface for users.

📌 Project Overview

This project uses:

🐍 Python

🌐 Flask (Backend)

🎨 HTML, CSS, JavaScript (Frontend)

🤖 Machine Learning Model (.pkl file)

🗄 SQLite Database

📊 Cleaned Animal Disease Dataset

The model is trained using a cleaned dataset and deployed through a Flask web server.

📂 Project Structure
Animal-Health-Prediction-main/
│
├── app.py                          # Main Flask application
├── config.py                       # Configuration settings
├── config.py.example               # Sample config template
├── requirements.txt                # Project dependencies
├── project3_code.pkl               # Trained ML model
├── cleaned_animal_disease_prediction.csv  # Dataset
├── animal_health.db                # SQLite database
│
├── index.html                      # Frontend main page
├── style.css                       # Styling file
├── script.js                       # Frontend logic
│
├── cat.jpg                         # Sample image
├── dog.jpg                         # Sample image
│
└── README.md                       # Project documentation
🚀 Features

Disease prediction using Machine Learning

Clean and responsive UI

Flask backend integration

SQLite database support

Easy configuration using config.py

Pre-trained model included

🛠 Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/your-username/Animal-Health-Prediction.git
cd Animal-Health-Prediction-main
2️⃣ Create Virtual Environment (Recommended)
python -m venv venv

Activate it:

Windows:

venv\Scripts\activate

Mac/Linux:

source venv/bin/activate
3️⃣ Install Dependencies
pip install -r requirements.txt
4️⃣ Configure Environment

Rename config.py.example to config.py

Update necessary configuration values if required

5️⃣ Run the Application
python app.py

Open your browser and visit:

http://127.0.0.1:5000/
🤖 Machine Learning Model

Model file: project3_code.pkl

Dataset used: cleaned_animal_disease_prediction.csv

The model predicts diseases based on symptom input.

🗄 Database

Database file: animal_health.db

Used for storing prediction records (if enabled in app).

📋 Requirements

Main dependencies (see requirements.txt for full list):

Flask

pandas

numpy

scikit-learn

sqlite3

Install all dependencies using:

pip install -r requirements.txt
📸 Screenshots (Optional Section)

You can add screenshots here after uploading images to your repository.

Example:

![Home Page](screenshots/home.png)

👨‍💻 Author

Akhil Subudhi
GitHub: https://github.com/akhilsubudhi

📄 License

This project is open-source and available under the MIT License.
