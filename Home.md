<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌾 VajraSOS - Weather Alert System for Farmers</h1>
<p>Welcome to the official wiki for <strong>VajraSOS</strong>, a smart agricultural solution designed to keep farmers informed and safe by delivering AI-powered, real-time weather alerts directly to their phones.</p>
<hr>
<h2>🚀 Project Overview</h2>
<p>VajraSOS is a weather monitoring and alert system that helps farmers by:</p>
<ul>
<li>
<p>Monitoring weather data via AI (Google Gemini API)</p>
</li>
<li>
<p>Fetching farmer location data from Firebase</p>
</li>
<li>
<p>Checking for critical conditions (e.g. storms, heatwaves)</p>
</li>
<li>
<p>Sending alerts via SMS using Twilio</p>
</li>
</ul>
<p>This project was developed as part of the <strong>Hack2Skill Google Solution Challenge 2025</strong> to address <strong>UN SDG 13: Climate Action</strong> and <strong>UN SDG 2: Zero Hunger</strong>.</p>
<hr>

<hr>
<h2>🛠️ Tech Stack</h2>

Technology | Usage
-- | --
Firebase Firestore | Farmer data storage
Firebase Admin SDK | Firestore access
Google Gemini API | AI-based weather summary generation
Twilio | SMS alerts
Python | Main programming language
schedule (lib) | Periodic weather checking
dotenv | Secure credential management


<hr>
<h2>🔧 Features</h2>
<ul>
<li>
<p>🌤️ AI-generated weather reports</p>
</li>
<li>
<p>⚠️ Alert detection system (e.g., storms, floods, droughts)</p>
</li>
<li>
<p>📩 Twilio SMS notifications</p>
</li>
<li>
<p>🔄 Hourly job scheduling</p>
</li>
<li>
<p>🔐 Secure environment variable usage</p>
</li>
</ul>
<hr>
<h2>🔗 Setup Guide</h2>
<h3>1. Clone the Repository</h3>
<pre><code class="language-bash">git clone https://github.com/your-username/vajrasos.git
cd vajrasos
</code></pre>
<h3>2. Create &amp; Activate Virtual Environment</h3>
<pre><code class="language-bash">python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
</code></pre>
<h3>3. Install Dependencies</h3>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
<h3>4. Create <code inline="">.env</code> File</h3>
<p>Add your credentials to a <code inline="">.env</code> file:</p>
<pre><code>TWILIO_ACCOUNT_SID=your_sid
TWILIO_AUTH_TOKEN=your_token
TWILIO_PHONE_NUMBER=+1xxxxxxx
GEMINI_API_KEY=your_gemini_api_key
</code></pre>
<h3>5. Add Firebase Admin SDK JSON</h3>
<p>Download your <code inline="">firebase-adminsdk.json</code> from Firebase Console and place it in the project root.</p>
<h3>6. Run the Project</h3>
<pre><code class="language-bash">python main.py
</code></pre>
<hr>
<h2>📁 Project Structure</h2>
<pre><code>vajrasos/
├── main.py                  # Main application logic
├── requirements.txt         # Python dependencies
├── .env                     # Environment secrets (not pushed)
├── firebase-adminsdk.json   # Firebase credentials (not pushed)
├── README.md                # Project overview
</code></pre>
<hr>
<h2>📤 Deployment (In Progress)</h2>
<p>To simplify and safely deploy:</p>
<ul>
<li>
<p>Use GitHub for version control</p>
</li>
<li>
<p>Use services like <strong>Render</strong>, <strong>Railway</strong>, or <strong>Google Cloud Run</strong> to host</p>
</li>
<li>
<p>Store secrets securely using these platforms' environment config tools</p>
</li>
<li>
<p>Ensure <code inline="">.env</code> and <code inline="">*.json</code> are added to <code inline="">.gitignore</code></p>
</li>
</ul>
<hr>
<h2>🔐 GitHub Safety</h2>
<p><strong>DO NOT</strong> commit these files:</p>
<pre><code>.env
*.json
__pycache__/
</code></pre>
<p>Always double-check before pushing changes.</p>
<hr>
<h2>📹 Demo Script (3 Min Outline)</h2>
<ol>
<li>
<p><strong>Intro</strong>: Project name, purpose, UN SDGs</p>
</li>
<li>
<p><strong>Tech Used</strong>: Firebase, Gemini, Twilio</p>
</li>
<li>
<p><strong>How it Works</strong>: Show Firebase DB → AI weather prompt → SMS Alert</p>
</li>
<li>
<p><strong>Live Run</strong>: Trigger <code inline="">main.py</code>, get real-time alert</p>
</li>
<li>
<p><strong>Outro</strong>: Impact, future scope, thanks</p>
</li>
</ol>
<hr>
<h2>🤝 Contributing</h2>
<p>Pull requests are welcome! Open issues for feedback or collaboration.</p>
<hr>
<h2>📬 Contact</h2>
<p>Project by: [Your Team Name or Developer Name]<br>
Hack2Skill Google Solution Challenge 2025</p>
<hr>
<h2>⭐️ Star &amp; Support</h2>
<p>If this project helped or inspired you, drop a ⭐ on the repo!</p></body></html><!--EndFragment-->
</body>
</html>