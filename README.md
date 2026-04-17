🚀 Network Traffic Analysis & Intrusion Detection System (IDS)
📌 Overview

This project is an end-to-end Network Traffic Analysis and Intrusion Detection System (IDS) built using PyShark, Python, Pandas, and Machine Learning.

It analyzes network traffic data and classifies it as Normal or Attack using a supervised learning approach.

🎯 Objectives
Capture and process network packet data
Perform Exploratory Data Analysis (EDA) on traffic patterns
Build a Machine Learning model for intrusion detection
Identify suspicious network activity using data-driven insights

🛠️ Tech Stack
Python
PyShark (packet analysis)
Pandas, NumPy (data processing)
Matplotlib, Seaborn (visualization)
Scikit-learn (machine learning)

📂 Dataset
NSL-KDD Dataset (KDDTrain+.txt)
Contains labeled network traffic data:
normal → legitimate traffic
attack → malicious activity

⚙️ Project Pipeline
PyShark (Packet Processing)
        ↓
Data Collection (CSV / Dataset)
        ↓
EDA (Graphs & Insights)
        ↓
Data Preprocessing (Encoding, Cleaning)
        ↓
Machine Learning Model (Random Forest)
        ↓
Evaluation (Accuracy, Confusion Matrix)
        ↓
Insights (Feature Importance)


📊 Exploratory Data Analysis (EDA)

Performed analysis using:

Distribution of Normal vs Attack traffic
Protocol analysis (TCP, UDP, ICMP)
Service-based traffic patterns
Connection flags analysis
Feature correlation heatmap
Source vs Destination byte patterns

🤖 Machine Learning Model
Model: Random Forest Classifier
Task: Binary Classification (Normal vs Attack)
Evaluation Metrics:
Accuracy
Confusion Matrix
Precision, Recall, F1-score

📈 Key Features
Packet-level analysis using PyShark
Data preprocessing with one-hot encoding
Visualization of traffic patterns
Detection of suspicious activity
Feature importance analysis

📊 Results
Achieved high accuracy in detecting malicious traffic
Identified key features contributing to network attacks
Successfully classified traffic into normal vs attack

📁 Project Structure
DPI_Project/
│
├── data/
│   └── KDDTrain+.txt
│
├── notebooks / scripts
│   └── main.ipynb / main.py
│
├── README.md
└── requirements.txt

▶️ How to Run
1. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn pyshark
2. Run the project
python main.py

💡 Future Improvements
Real-time packet capture using PyShark
Streamlit dashboard for live monitoring
Advanced ML models (XGBoost, Deep Learning)
Anomaly detection using unsupervised learning

📌 Conclusion

This project demonstrates how network traffic data, data analysis, and machine learning can be combined to build an effective Intrusion Detection System, bridging the gap between Data Analytics and Cybersecurity.

🙌 Author
Manish Pal