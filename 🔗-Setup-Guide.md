
🔗 Setup Guide

1. Clone the Repository

git clone https://github.com/your-username/vajrasos.git
cd vajrasos

2. Create & Activate Virtual Environment

python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`

3. Install Dependencies

pip install -r requirements.txt

4. Create .env File

Add your credentials to a .env file:

TWILIO_ACCOUNT_SID=your_sid
TWILIO_AUTH_TOKEN=your_token
TWILIO_PHONE_NUMBER=+1xxxxxxx
GEMINI_API_KEY=your_gemini_api_key

5. Add Firebase Admin SDK JSON

Download your firebase-adminsdk.json from Firebase Console and place it in the project root.

6. Run the Project

python main.py

📁 Project Structure

vajrasos/
├── main.py                  # Main application logic
├── requirements.txt         # Python dependencies
├── .env                     # Environment secrets (not pushed)
├── firebase-adminsdk.json   # Firebase credentials (not pushed)
├── README.md                # Project overview

📤 Deployment (In Progress)

To simplify and safely deploy:

Use GitHub for version control

Use services like Render, Railway, or Google Cloud Run to host

Store secrets securely using these platforms' environment config tools

Ensure .env and *.json are added to .gitignore

🔐 GitHub Safety

DO NOT commit these files:

.env
*.json
__pycache__/

Always double-check before pushing changes.