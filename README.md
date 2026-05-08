🐍 Flask App on Vercel
⚡ Python Backend with Serverless Deployment
🚀 Overview

This project is a Python-based web application built using Flask, deployed on Vercel serverless infrastructure.

It demonstrates how to:

Build lightweight APIs using Flask
Use NumPy for computation
Deploy Python apps on Vercel using serverless functions
🎯 Purpose
Provide a backend API service
Perform numerical computations using NumPy
Enable fast deployment without managing servers
⚙️ Tech Stack
Backend
Python
Flask
NumPy
Gunicorn
Deployment
Vercel (Serverless Functions)
📁 Project Structure
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── vercel.json         # Vercel configuration
└── README.md
📦 Dependencies
flask
numpy
gunicorn
⚡ Vercel Configuration
{
  "version": 2,
  "builds": [
    {
      "src": "app.py",
      "use": "@vercel/python"
    }
  ],
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "app.py"
    }
  ]
}
🔍 What This Does
Routes all requests to app.py
Uses Vercel’s Python runtime
Converts Flask app into a serverless endpoint
▶️ Running Locally
1️⃣ Install Dependencies
pip install -r requirements.txt
2️⃣ Run Flask App
python app.py

Or using Gunicorn:

gunicorn app:app
