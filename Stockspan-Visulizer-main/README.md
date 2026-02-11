# Stockspan-Visualizer

## Overview

**Stockspan-Visualizer** is an interactive, AI-powered web application for visualizing and analyzing stock market trends using fundamental Data Structures & Algorithms (DSA) such as stock span, moving averages, and simulated social sentiment intelligence. It enables users to upload real stock data or generate sample data, perform real-time analysis, and query an AI assistant with natural language or voice commands. The app is structured for clarity, extendibility, and educational value, making it ideal for both learning and practical stock analytics.

---

## ✨ Features

- **CSV Data Upload**: Upload your own stock market data (.csv) for custom analysis.
- **Sample Data Generation**: Instantly create realistic sample financial datasets for demonstration or practice.
- **Stock Span Analysis**: Visualize classic DSA stack-based span results for bullish/bearish momentum detection.
- **Moving Averages**: Calculate and visualize short- and long-term (5, 10, 20 day) price trends using queue-based rolling averages.
- **Simulated Sentiment Analysis**: Gauge market sentiment using simulated social media data for each trading day.
- **Correlation Insights**: Assess the relationship between behavioral sentiment and technical price trends (Pearson correlation).
- **Technical Dashboard**: Interactive charts and key market metrics rendered using React and TailwindCSS.
- **Conversational AI**: Ask natural-language questions ("What’s the 10-day MA?", "Should I buy or sell?")—with instant tailored answers.
- **Voice Interface**: Hands-free query support via speech recognition and synthesis (browser permitting).

---

## 🏗️ Modules / Architecture

### Main Folders & Files
- **src/App.tsx**: Top-level container, manages data state, tab navigation, and orchestrates workflow.
- **src/components/**:
  - `DataUploader.tsx`: Handles CSV parsing/validation and sample dataset generation/download.
  - `StockChart.tsx`: SVG-based price, moving average, span, and sentiment plotting.
  - `AnalysisResults.tsx`: Calculates, formats, and displays technical/sentiment metrics and insights.
  - `ConversationalInterface.tsx`: Chatbox with natural language + voice AI assistant.
- **src/types/index.ts**: TypeScript models for stock data, moving average, sentiment, chat message, etc.
- **src/utils/**:
  - `stockSpanCalculator.ts`: Efficient \(O(n)\) stack algorithm for span computation.
  - `movingAverageCalculator.ts`: Queue-based sliding window calculation for multiple moving averages.
  - `sentimentAnalyzer.ts`: Simulated social sentiment, behavioral stats, and sentiment-span correlation.
  - `dataGenerator.ts`: Realistic sample OHLCV stock data creation for demos/testing.
  - `conversationalAI.ts`: Natural language intent recognition and response for stock queries.
  - `voiceInterface.ts`: Voice recognition and speech synthesis integration.

---

## ⚙️ Workflow
1. **Start App** (`npm run dev`):
   - Loads the UI with navigation for Upload, Visualization, Analysis, & AI Assistant tabs.
2. **Upload/Generate Data**:
   - Accepts a well-formatted CSV file or generates a sample.
   - Data is parsed, dates sorted, and validated (must include columns: Date, Open, High, Low, Close, Volume).
3. **Run Analysis**:
   - **Stock Span** (DSA/Stack): For each day, computes number of prior consecutive days with price ≤ today; higher = bullish momentum.
   - **Moving Averages** (DSA/Queue): Calculates rolling averages for 5, 10, 20 days for trend detection.
   - **Sentiment Simulation**: Generates synthetic sentiment/volume/confidence per day, loosely simulating real-world behavioral finance signals.
   - **Correlation**: Pearson’s r computed between span and sentiment series for behavioral-technical synergy.
4. **Visualization Tab**:
   - Chart displays OHLC prices, overlays moving averages, marks span (momentum), and sentiment bars.
5. **Analysis Tab**:
   - Shows key metrics: average span, price change %, sentiment %, correlation, technical summary, insights, and breakdown of algorithms.
6. **Conversational/AI Assistant Tab**:
   - Query about technicals, span, averages, recommendations, extremes, or request natural-language guidance. Voice mode is available (with browser support).

---

## 🧮 Algorithms Explained
### Stock Span Problem
- Classic DSA interview problem using a stack track prior highs.
- \(O(n)\) time, adds `span` to each data point for visual and analytical use.

### Moving Average Calculation
- Uses a queue/sliding window for rolling average on `close` prices.
- Simultaneously tracks 5, 10, and 20 day means for rapid reference.

### Sentiment Simulation
- Artificially generates sentiment and volume using daily price change, random noise, and pseudo-confidence. (Replaceable with live API integration in production.)

### Correlation Calculation
- Computes Pearson’s correlation between daily sentiment and span as a measure of behavioral finance coupling.

### Conversational AI
- Natural-language intent patterns support queries for technical stats, recommendations (Buy/Sell/Hold), and explanations—returns friendly, actionable insights.

---

## 💡 Example User Journeys
- **Visualize Your Market Data**: Upload your portfolio’s historical data and get live span, MA, and sentiment charts galore—plus tailored technical analysis.
- **Learn DSA in Finance**: See textbook stack/queue algorithms in action on real-world market problems.
- **Conversational Trading Guidance**: Ask the assistant, "What’s the momentum today?" or "Should I buy or sell?"—get explainable, data-driven answers.

---

## 📈 CSV Data Format
- **Headers Required**: Date, Open, High, Low, Close, Volume
- **Date Format**: YYYY-MM-DD (e.g., 2024-01-15)
- Ensure data is ascending by date.

---

## 🛠️ Tech Stack
- **Frontend**: React, TypeScript, Vite
- **Styling**: Tailwind CSS
- **Visualization**: SVG + custom logic (no heavy charting dependencies)
- **AI & Voice**: Custom logic using browser Web Speech API (no cloud backends)

---

## 🚀 Running Locally
1. Clone repository & install dependencies:
    ```bash
    npm install
    ```
2. Start in development mode:
    ```bash
    npm run dev
    ```
3. Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🤝 Contributing
- Issues and pull requests welcome! Design is modular for easy extensibility (swap better AI or behavioral models, add indicators, etc.)

---

## 📚 Further Reading
- [Stock Span Problem - GeeksForGeeks](https://www.geeksforgeeks.org/the-stock-span-problem/)
- [Moving Averages Explained](https://www.investopedia.com/terms/m/movingaverage.asp)
- [Behavioral Finance & Market Sentiment](https://www.investopedia.com/terms/b/behavioralfinance.asp)

---

## © 2025 Stockspan-Visualizer
- For educational and demonstration purposes. No investment advice provided.
