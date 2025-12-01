# 📈 AI-Powered Stock Analysis Agent

An intelligent stock analysis application that combines technical indicators with fundamental analysis using Google Gemini AI to provide actionable investment recommendations.

## 🚀 Features

- **Real-time Stock Data**: Fetches live market data using Yahoo Finance API
- **Technical Analysis**: Calculates key indicators (RSI, MACD, Moving Averages, Volume Analysis)
- **Fundamental Analysis**: Extracts P/E ratios, market cap, dividend yield, and other metrics
- **AI-Powered Recommendations**: Uses Google Gemini 2.5 Flash for intelligent BUY/HOLD/SELL decisions
- **Interactive Dashboard**: Clean Streamlit interface with charts and metrics visualization
- **Risk Assessment**: Provides confidence scores and risk analysis for each recommendation

## 🛠️ Technology Stack

- **Frontend**: Streamlit
- **AI Model**: Google Gemini 2.5 Flash
- **Data Source**: Yahoo Finance (yfinance)
- **Technical Analysis**: TA-Lib indicators
- **Backend**: Python 3.12+

## 📊 Technical Indicators

- **Moving Averages**: SMA20, SMA50, SMA200
- **Momentum**: RSI (14-period)
- **Trend**: MACD with signal line and histogram
- **Volume**: 20-day average volume ratio
- **Price Range**: 52-week high/low analysis

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/stock-analyze-agent.git
   cd stock-analyze-agent
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   ```bash
   # Create .env file
   echo "GEMINI_API_KEY=your_gemini_api_key_here" > .env
   ```

4. **Run the application**
   ```bash
   streamlit run stock.py
   ```

## 🔑 API Setup

1. Get your Gemini API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Add it to your `.env` file:
   ```
   GEMINI_API_KEY=your_actual_api_key_here
   ```

## 💡 Usage

1. **Launch the app**: Run `streamlit run stock.py`
2. **Enter ticker symbol**: Input any valid stock symbol (e.g., AAPL, MSFT, GOOGL)
3. **Select timeframe**: Choose from 1y, 6mo, or 3mo price history
4. **Get AI analysis**: Click "Analyze" for comprehensive investment recommendation

## 📈 Sample Analysis Output

```json
{
  "action": "BUY",
  "confidence": 85,
  "technical_summary": "Strong uptrend with price above all moving averages...",
  "fundamental_summary": "Reasonable valuation with P/E of 28.5...",
  "risks": ["Market volatility", "Sector rotation risk"],
  "notes": "Consider position sizing due to recent momentum"
}
```

## 🎯 Investment Decision Logic

- **BUY**: Price > SMA50 & SMA200, MACD ≥ 0, RSI 45-65, reasonable valuation
- **SELL**: Price < SMA200, MACD < 0, RSI < 40, or excessive valuation
- **HOLD**: Mixed signals or insufficient data for clear direction

## ⚠️ Disclaimer

This application is for educational purposes only. Not financial advice. Always conduct your own research and consult with financial professionals before making investment decisions.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- [Live Demo](https://your-app-url.streamlit.app) (if deployed)
- [Documentation](https://github.com/yourusername/stock-analyze-agent/wiki)
- [Issues](https://github.com/yourusername/stock-analyze-agent/issues)

## 📞 Contact

Your Name - [@yourtwitter](https://twitter.com/yourtwitter) - your.email@example.com

Project Link: [https://github.com/yourusername/stock-analyze-agent](https://github.com/yourusername/stock-analyze-agent)