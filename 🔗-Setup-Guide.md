<html>
<body>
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

</body>
</html>