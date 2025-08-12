Weather App
A simple, responsive, and visually appealing weather application built with HTML, CSS, and JavaScript. It fetches real-time weather data using the OpenWeatherMap API and displays temperature, weather description, wind speed, and date/time for any given city.

📌 Features
🌤 Live Weather Data – Fetches current weather details from OpenWeatherMap.

📍 City Search – Search for weather by entering a city name.

🖼 Weather Icon Display – Displays an icon based on the current weather.

⏱ Live Date & Time – Shows the current date and time using Moment.js.

💻 Responsive UI – Styled with modern design using CSS3 and Animate.css.

📂 Project Structure
graphql
Copy
Edit
│── index.html      # Main HTML structure  
│── style.css       # Styling for the app  
│── main.js         # JavaScript logic and API calls  
⚙️ Technologies Used
HTML5 – Page structure

CSS3 – Styling and animations

JavaScript (ES6) – Dynamic behavior

jQuery – DOM manipulation

Moment.js – Date and time formatting

Animate.css – Entry animations

OpenWeatherMap API – Weather data

🚀 Installation & Deployment
1️⃣ Clone the Repository
bash
Copy
Edit
git clone https://github.com/your-username/weather-app.git
cd weather-app
2️⃣ Set Up API Key
Go to OpenWeatherMap API

Sign up for a free account

Get your API key from the dashboard

Open main.js and replace:

javascript
Copy
Edit
const apiKey = 'YOUR_API_KEY';
with your own key.

3️⃣ Run Locally
Since this is a static HTML project, you can simply open index.html in your browser.

For better development experience, you can run it with a local server:

bash
Copy
Edit
# Using VS Code
Install Live Server extension → Right click index.html → "Open with Live Server"

# Or using Python
python -m http.server 5500
Then open http://localhost:5500 in your browser.

4️⃣ Deploy Online
You can easily deploy this app for free using:

GitHub Pages – Push your code to GitHub → Settings → Pages → Select branch

Netlify – Drag & drop your folder on Netlify Drop

Vercel – Import your repository on Vercel
