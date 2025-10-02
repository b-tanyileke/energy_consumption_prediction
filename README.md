#  Energy Demand Forecasting Using LSTM

This project uses an LSTM and GRU neural networks to forecast household electricity consumption based on time series data. The data is processed, resampled, and used to train a model that predicts future energy usage.

---

##  Dataset

- **Source**: UCI Machine Learning Repository   
- **Name**: Individual Household Electric Power Consumption  
- **Description**: Minute-by-minute measurements of active power usage over 4 years.

---

## Installation

1. Clone the repository:
```bash
git clone https://github.com/b-tanyileke/energy_consumption_prediction.git
cd energy_consumption_prediction
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run code cells

---

##  Technologies Used

- Python
- Pandas, NumPy
- TensorFlow / Keras
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

##  Workflow

1. Load and clean the dataset
2. Resample to hourly energy consumption
3. Normalize values using MinMaxScaler
4. Create input/output sequences for supervised learning
5. Split data into training and testing sets
6. Train a LSTM and GRU models
7. Evaluate and visualize predictions
8. Tune models using Keras Tuner 

---

##  Results

- Predicts energy usage one hour ahead
- Adapted to forecast further into the future (e.g., daily)
- GRU models tend to perform better than LSTM models

---

## Repository Structure

energy_consumption_prediction/

    energy_consumption_prediction.ipynb       training notebook

    requirements.txt                          dependencies

    README.md                                 this file

    .gitignore                                ignores cache/checkpoints

---

##  Future Improvements

- Add weather or appliance usage as additional features
- Deploy model via Gradio/Streamlit dashboard
