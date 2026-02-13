# VirtusFit
VirtusFit is a Virtual Dressing Room application that allows users to virtually try on outfits using digital visualization techniques. The system enhances online shopping by providing a realistic preview of clothing fit and appearance before purchase.

👗 VirtusFit – Virtual Dressing Room

VirtusFit is a Computer Vision-based Virtual Dressing Room that allows users to virtually try on outfits using real-time face and body detection. The system overlays clothing items onto the user’s image to simulate a realistic trial experience, enhancing online shopping interaction.

🚀 Features

Real-time face & landmark detection

Virtual outfit overlay simulation

Flask-based web interface

Haarcascade & facial landmark model integration

Interactive and user-friendly UI

🛠 Tech Stack

Python

Flask

OpenCV

dlib

HTML, CSS, JavaScript

📂 Project Structure
├── data/                 # Haarcascade & landmark models
├── static/               # CSS, JS, images
├── templates/            # HTML templates
├── flask_app.py          # Main Flask app
├── virtual_trial.py      # Virtual try-on logic
├── requirements.txt

⚙️ Setup Instructions

Clone the repository

Install dependencies:

pip install -r requirements.txt


Download the facial landmark model from:
http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2

Place it inside the data/ folder

Run the application:

python flask_app.py

🎯 Objective

To enhance e-commerce experiences by reducing return rates through intelligent virtual garment visualization.
