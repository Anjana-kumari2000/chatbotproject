🏦 Banking Loan Chatbot

An AI-powered Banking Loan Chatbot developed using Python, Rasa, Flask, HTML, CSS, JavaScript, and SQLite/MySQL.

The chatbot helps users with banking and loan-related services such as:

- Loan Inquiry
- EMI Calculation
- Loan Eligibility Check
- Loan Tracking
- Banking FAQs
- Customer Support
 
 # 🎯 Objectives

The main objectives of this project are:

- Automate banking customer support
- Provide 24/7 loan assistance
- Reduce human workload
- Improve customer interaction
- Provide instant loan-related information
- Help users calculate EMI
- Track loan applications

 # Python Version and Rasa Version for Banking Loan Chatbot
✅ Recommended Versions
Software	Recommended Version
Python	3.10.11
pip install rasa==3.6.20
pip	Latest
Flask	2.x

 # 🛠️ Software Requirements
Required Software
Python 3.10
VS Code
Rasa
Flask
Git

🚀 How To Run Project
Step 1 — Open Project Folder
cd chatbotproject
Step 2 — Activate Virtual Environment
.venv\Scripts\activate
Step 3 — Train Rasa Model
rasa train

This command creates chatbot trained model.

Step 4 — Start Action Server

Open NEW terminal:

rasa run actions

Action server handles custom Python actions.

Step 5 — Start Rasa Server

Open another NEW terminal:

rasa run --enable-api --cors "*"

This starts chatbot API server.

Step 6 — Run Flask App
Open another NEW terminal:

python app.py
🌐 Open Browser
http://127.0.0.1:5000
🧪 Testing Commands
Talk with chatbot in terminal
rasa shell
Check Stories
rasa data validate
Retrain Model
rasa train

🔥 Future Scope
Voice Banking Assistant
WhatsApp Banking Bot
AI Recommendation Engine
Multi-language Support
Banking Dashboard
Loan Fraud Detection
OTP Verification
