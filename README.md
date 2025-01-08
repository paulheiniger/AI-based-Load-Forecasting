# Energy Load Forecasting with Machine Learning

## Project Description
This project tackles the critical challenge of forecasting energy consumption in smart grids, leveraging machine learning techniques. The system integrates weather, temporal, and historical data to accurately predict energy loads, supporting better grid management, renewable energy integration, and minimizing energy waste.

---

## Table of Contents

1. [Installation and Setup](#installation-and-setup)
2. [Features](#Features)
2. [Technologies Used](#technologies-used)
5. [How It Works](#how-it-works)
6. [Results](#results)
7. [Sample Usage in Streamlit](#Sample-Usage-in-Streamlit)
8. [Future Work](#future-work)
9. [Contributing](#contributing)
10. [License](#license)

---

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/energy-forecasting.git
   cd energy-forecasting
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv env
   source env/bin/activate  # On Windows: `env\Scripts\activate`
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the Streamlit app:
   ```bash
   streamlit run app.py
   ```

---

## Features
1. **Synthetic Data Generation:**
   - Simulates realistic German energy consumption patterns with variations due to time, weather, and holidays.

2. **Data Preprocessing:**
   - Temporal features like hour, day, and month.
   - Weather-related features: temperature, humidity, and wind speed.
   - Normalization and scaling for machine learning.

3. **Machine Learning Models:**
   - **Linear Regression:** Baseline model for comparison.
   - **ARIMA:** Traditional time-series model.
   - **LSTM Neural Network:** Captures sequential dependencies for accurate predictions.
   - **XGBoost:** Gradient boosting for structured data.

4. **Performance Evaluation:**
   - Metrics: Mean Absolute Error (MAE), Root Mean Squared Error (RMSE).

5. **Real-Time Deployment:**
   - User-friendly interface using Streamlit for real-time energy predictions.

---
## Technologies Used
- **Programming Language:** Python
- **Libraries:** TensorFlow, Scikit-learn, Pandas, NumPy, XGBoost, Matplotlib, Streamlit
- **Tools:** Joblib for model persistence
- **Synthetic Data:** Custom Python script for generating German-specific energy consumption patterns

---

## How It Works
1. **Data Collection:** Historical data is combined with weather and time-based features.
2. **Preprocessing:** Data is cleaned, normalized, and engineered for optimal input.
3. **Model Training:** Models are trained and evaluated on key metrics.
4. **Deployment:** The best-performing model (XGBoost) is integrated into a Streamlit app for real-time predictions.

---

## Results
- **Best Model:** XGBoost
  - MAE: 213.79
  - RMSE: 332.89

The project demonstrates significant improvements in forecasting accuracy, aiding better grid management and renewable energy integration.

---

### Sample Usage in Streamlit
After completing the installation, follow these steps to use the Streamlit application:

1. Open the Streamlit app by running:
   ```bash
   streamlit run streamlit_app.py
2. Adjust parameters in the sidebar:
   Temperature: Enter the temperature in °C.
   Humidity: Set the percentage humidity.
   Hour of the Day: Use the slider to select the hour (0-23).
3. Click the Predict Energy Load button.
4. The app will display:
   Predicted Energy Load: The forecasted energy consumption in kWh.
   A table summarizing the input parameters for reference.
5. Repeat with different parameters to observe real-time predictions.


## Future Work
- Extend the system to support multiple regions.
- Expand support for real-world datasets.
- Explore advanced architectures like Transformers.
- Integrate with IoT-based smart grids.
- Add real-time continuous learning capabilities.

---

## Contributing
Contributions are welcome! Please fork the repository and submit a pull request.

---

## License
This project is licensed under the MIT License. See the LICENSE file for details.
