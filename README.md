📈 Stock Price Prediction using Machine Learning & Deep Learning

A comprehensive stock price prediction project that uses multiple Machine Learning and Deep Learning algorithms to forecast stock closing prices based on historical market data and technical indicators.

🚀 Features
Downloads historical stock market data using Yahoo Finance
Calculates technical indicators such as:
Moving Average (MA5, MA20)
Relative Strength Index (RSI)
MACD
Signal Line
Data preprocessing and feature scaling
Trains multiple prediction models
Hyperparameter tuning using GridSearchCV
Compares model performance using common evaluation metrics
Visualizes prediction results
🛠️ Technologies Used
Python
NumPy
Pandas
Matplotlib
Seaborn
Scikit-learn
XGBoost
TensorFlow / Keras
SciKeras
Yahoo Finance API (yfinance)
📂 Project Structure
Stock-Price-Prediction/
│
├── Untitled2.ipynb          # Main Jupyter Notebook
├── README.md                # Project Documentation
└── requirements.txt         # Python Dependencies (optional)
📊 Models Implemented

The project compares the performance of multiple algorithms:

Linear Regression
Random Forest Regressor
XGBoost Regressor
Support Vector Regression (SVR)
LSTM (Long Short-Term Memory Neural Network)

Each model is trained and evaluated on the same dataset for comparison.

📈 Technical Indicators Used

The following indicators are generated from historical stock prices:

MA5 (5-Day Moving Average)
MA20 (20-Day Moving Average)
RSI (Relative Strength Index)
MACD
Signal Line

These indicators help improve prediction accuracy by providing market trend information.

📥 Dataset

Historical stock data is downloaded directly from Yahoo Finance.

Example:

ticker = "AAPL"
start = "2015-01-01"
end = "2023-12-31"

You can easily replace the ticker with any publicly traded stock.

Examples:

AAPL
MSFT
TSLA
GOOG
AMZN
META
⚙️ Installation

Clone the repository:

git clone https://github.com/yourusername/Stock-Price-Prediction.git

cd Stock-Price-Prediction

Install the required packages:

pip install -r requirements.txt

or manually:

pip install numpy pandas matplotlib seaborn scikit-learn tensorflow xgboost scikeras yfinance
▶️ Running the Project

Launch Jupyter Notebook:

jupyter notebook

Open:

Untitled2.ipynb

Run all cells sequentially.

📊 Evaluation Metrics

Each model is evaluated using:

RMSE (Root Mean Squared Error)
MAE (Mean Absolute Error)
R² Score

These metrics help compare prediction accuracy across models.

📌 Workflow
Download Stock Data
        │
        ▼
Feature Engineering
(MA, RSI, MACD)
        │
        ▼
Data Preprocessing
        │
        ▼
Train/Test Split
        │
        ▼
Model Training
        │
        ▼
Prediction
        │
        ▼
Performance Evaluation
        │
        ▼
Comparison of Models
📷 Sample Output

The notebook generates:

Historical stock price visualization
Predicted vs Actual stock prices
Model comparison based on evaluation metrics
🔮 Future Improvements
Real-time stock prediction
Streamlit or Flask web application
Multi-stock forecasting
Sentiment analysis using financial news
Transformer-based deep learning models
Deployment using Docker and cloud services
🤝 Contributing

Contributions are welcome.

Fork the repository
Create a new feature branch
git checkout -b feature-name
Commit your changes
git commit -m "Added new feature"
Push to GitHub
git push origin feature-name
Open a Pull Request
📄 License

This project is licensed under the MIT License.
