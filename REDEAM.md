Stock Analysis & Prediction Dashboard
📖 Overview

This project is a single-page, interactive web application designed for analyzing and predicting stock market data. It provides a user-friendly dashboard to visualize historical stock prices, perform technical analysis using moving averages, and view simulated next-day price predictions. The application is built with vanilla HTML, CSS (Tailwind CSS), and JavaScript, fetching live data from the Alpha Vantage API.
✨ Features

    Live Stock Data: Fetches real-time and historical stock data using the Alpha Vantage API.

    Top 5 Dashboard: The main page automatically loads and displays predictions for 5 major stocks (AAPL, GOOGL, MSFT, AMZN, TSLA).

    Dynamic Search: Analyze any valid stock symbol by entering it into the search bar.

    Interactive Charts: Utilizes Chart.js to create beautiful and responsive charts for:

        Historical Price Data

        Moving Average (MA) Analysis (50, 100, and 200-day)

        Model Performance (Actual vs. Predicted Price)

    Simulated ML Predictions: Provides a simulated next-day closing price prediction based on recent price momentum.

    Responsive Design: A clean, modern UI built with Tailwind CSS that works seamlessly on desktop, tablets, and mobile devices.

    Smooth Animations: Incorporates subtle animations for a fluid and engaging user experience.

🛠️ How to Set Up and Run

This is a standalone HTML application, so no web server or complex setup is required. You just need a modern web browser.
Step 1: Get a Free API Key

The dashboard requires a free API key from Alpha Vantage to fetch stock data.

    Navigate to Alpha Vantage's website and claim your free API key. It's a quick process.

    You will receive a unique key (e.g., CGG7MOEYOZOKFJCT). Copy this key.

Step 2: Add the API Key to the File

    Open the stock_analysis_dashboard.html file in a text editor (like VS Code, Sublime Text, or even Notepad).

    Scroll down to the <script> section near the bottom of the file.

    Find the following line of code:

    const API_KEY = 'CGG7MOEYOZOKFJCT'; // Replace with your actual key

    Replace the existing key inside the quotes with the new API key you just copied.

Step 3: Run the Application

Simply open the stock_analysis_dashboard.html file in your web browser (like Chrome, Firefox, or Edge). The application will load and automatically fetch the data for the top 5 stocks.
💻 Technologies Used

    HTML5: For the core structure of the application.

    CSS3 & Tailwind CSS: For modern, responsive styling and layout.

    JavaScript (ES6+): For all interactivity, API calls, data processing, and DOM manipulation.

    Chart.js: For creating interactive and animated data visualizations.

    Alpha Vantage API: As the source for real-time and historical stock market data.

⚠️ Disclaimer

The prediction model used in this application is a simulation based on simple momentum and is for educational and demonstrational purposes only. It does not constitute financial advice. Please do not use this application for making real-world investment decisions.