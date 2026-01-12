# Real-Time Weather Dashboard 🌦️

A sleek, responsive weather application built to master Asynchronous JavaScript and real-time API integration. This project marks my transition from static web development to building dynamic, data-driven applications.

## 🚀 The Challenge
The goal was to build a bridge between a user's request and a global data provider. I focused on handling the unpredictability of external data while maintaining a seamless, "no-refresh" user experience.

## ✨ Key Features
* **Live Data Fetching:** Integrates with the OpenWeatherMap API for real-time global weather updates.
* **Dynamic UI Engine:** Updates temperature, humidity, and wind speed instantly via DOM manipulation.
* **State-Based Rendering:** Changes weather icons and themes dynamically based on current atmospheric conditions (Clouds, Rain, Clear, etc.).
* **Resilient Logic:** Robust error handling for 404 status codes (invalid city names) to ensure a smooth user journey.

## 🛠️ Technical Deep Dive
* **Asynchronous JavaScript:** Leveraged `Async/Await` and the `Fetch API` to manage network requests efficiently.
* **JSON Parsing:** Navigated complex data objects to extract and display specific weather metrics.
* **CSS Flexbox & Gradients:** Designed a modern UI that is fully responsive.
* **Math Logic:** Utilized `Math.round()` for clean, integer-based temperature display.

## 📚 What I Learned
- Working with APIs and asynchronous JavaScript  
- Fetching and handling real-time data  
- DOM manipulation  
- Error handling for invalid user inputs  
- Understanding the complete data flow (User → API → UI)  

## 📦 Installation & Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Rishita560/RealTime-Weather-App.git
2. Get your API Key Sign up for a free account at OpenWeatherMap to get your unique API key.
3. Configure the App Open index.html, scroll down to the <script> tag at the bottom of the file, and paste your key into the apiKey variable:
   const apiKey = "ENTER_YOUR_API_KEY";
4. Run the Project Simply open index.html in your browser (or use the Live Server extension in VS Code) to start checking the weather!
