# Olympics Data Analysis Web App

A comprehensive Streamlit web application for analyzing 120 years of Olympic history data. Explore medal tallies, country performance, athlete statistics, and overall Olympic trends through interactive visualizations.

## Overview

This project provides an interactive dashboard to analyze Olympic Games data spanning over a century. Users can explore medal statistics, compare countries, analyze individual athletes, and view comprehensive Olympic statistics through a user-friendly Streamlit interface.

## Features

- **Medal Tally**: View medal counts by year and country
  - Overall medal standings
  - Year-specific rankings
  - Country-specific performance history
  
- **Overall Analysis**: High-level Olympic statistics
  - Total editions held
  - Number of host cities
  - Sports and events covered
  - Athlete participation
  - Nations involved

- **Country-wise Analysis**: Deep dive into individual country performance
  - Medal evolution over time
  - Top 10 country rankings
  - Country-specific heatmaps
  - Athlete distributions by sport

- **Athlete-wise Analysis**: Individual athlete statistics
  - Top athletes by medal count
  - Age distribution analysis
  - Sport participation patterns
  - Historical athlete records

## Dataset

- **Source**: [Kaggle - 120 Years of Olympic History](https://www.kaggle.com/heesoo37/120-years-of-olympic-history-athletes-and-results)
- **Contents**: Complete records of Summer Olympics athletes and their event results
- **Coverage**: 1896-2016

## Project Structure

```
.
├── app.py                    # Main Streamlit application
├── preprocessor.py           # Data preprocessing module
├── helper.py                 # Helper functions for analysis
├── athlete_events.csv        # Olympic dataset
├── requirements.txt          # Python dependencies
├── setup.sh                  # Setup script
├── Procfile                  # Deployment configuration
└── README.md                 # Project documentation
```

## Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd olympic-data-analysis-main
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
venv\Scripts\activate  # On Windows
# source venv/bin/activate  # On macOS/Linux
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the Streamlit application:
```bash
streamlit run app.py
```

The app will open in your default web browser at `http://localhost:8501`

### Application Navigation

1. **Medal Tally**: Use the sidebar selectors to choose a specific year and/or country
2. **Overall Analysis**: View summary statistics and global Olympic trends
3. **Country-wise Analysis**: Select a country to analyze its Olympic performance
4. **Athlete-wise Analysis**: Explore individual athlete records and statistics

## Dependencies

- `streamlit` - Web application framework
- `pandas` - Data manipulation and analysis
- `plotly` - Interactive visualizations
- `matplotlib` - Static plotting
- `seaborn` - Statistical data visualization
- `scipy` - Scientific computing
- `numpy` - Numerical computing

## Project Modules

### `preprocessor.py`
Handles data preprocessing:
- Filters for Summer Olympics only
- Removes duplicate entries
- Performs one-hot encoding for medal types (Gold, Silver, Bronze)
- Standardizes team/region naming

### `helper.py`
Contains utility functions:
- `fetch_medal_tally()` - Retrieves medal counts filtered by year/country
- `country_year_list()` - Generates lists of available years and countries
- Additional analysis functions for visualization

### `app.py`
Main Streamlit application:
- Initializes the web interface
- Loads and preprocesses data
- Handles user interactions
- Renders visualizations

## Deployment

This project can be deployed on Heroku using the provided `Procfile`. Ensure all dependencies are listed in `requirements.txt` before deployment.

## Features to Explore

- Interactive filtering by year and country
- Dynamic data visualizations with Plotly
- Statistical analysis with Matplotlib and Seaborn
- Performance comparisons across Olympic editions
- Historical trend analysis

## License

This project is based on publicly available Olympic data from Kaggle.

## Contributing

Contributions are welcome! Feel free to fork this repository and submit pull requests with improvements or additional features.

## Support

For issues or questions, please open an issue in the repository.

---

**Last Updated**: February 2026
