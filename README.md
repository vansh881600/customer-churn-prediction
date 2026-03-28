# Customer Churn Prediction System

This project is a Streamlit-based intelligence platform designed to predict, analyze, and prevent customer attrition.

## Features
- **Prediction Console**: Individual customer churn prediction with detailed probability analysis.
- **Global Analytics Dashboard**: Visualize churn distribution, tenure, and monthly charges across the customer base.
- **Bulk Processing Engine**: Upload batch files (CSV/Excel) to process multiple customer profiles at once.

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/vansh881600/customer-churn-prediction.git
   ```
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Streamlit application:
   ```bash
   streamlit run Home.py
   ```

## Project Structure
- `Home.py`: The main entry point for the application.
- `pages/`: Individual Streamlit pages for Prediction, Analytics, and Bulk Processing.
- `churn_model.pkl`: Pre-trained machine learning model for churn prediction.
- `customer_data.csv`: Sample dataset for testing.

## License
MIT License
