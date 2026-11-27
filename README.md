# IBM Applied Data Science Capstone  
## SpaceX Falcon 9 First Stage Landing Prediction

### Project Overview
This project investigates whether the first stage of a SpaceX Falcon 9 rocket will successfully land after launch. The goal is to collect and analyze launch data, identify factors associated with landing success, and build machine learning classification models to predict landing outcomes.

### Project Objectives
- Collect SpaceX launch data using the SpaceX API and web scraping.
- Clean and prepare the data for analysis.
- Perform exploratory data analysis (EDA) using visualizations and SQL.
- Explore launch locations and landing outcomes using Folium.
- Build an interactive dashboard using Plotly Dash.
- Train and evaluate classification models to predict first-stage landing success.
- Present findings and conclusions.

### Tools and Technologies
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- SQL and SQLite
- Plotly and Plotly Dash
- Folium
- Scikit-learn
- Requests and BeautifulSoup

### Project Workflow

1. **Data Collection**
   - Retrieve launch records using the SpaceX API.
   - Collect supplementary information through web scraping.

2. **Data Wrangling**
   - Handle missing values.
   - Convert variables into appropriate data types.
   - Prepare the dataset for analysis and modeling.

3. **Exploratory Data Analysis**
   - Analyze launch outcomes and success rates.
   - Examine relationships between payload mass, launch site, orbit, and landing success.
   - Create visualizations to identify trends.

4. **SQL Analysis**
   - Query the launch dataset.
   - Examine launch sites, payloads, orbits, and landing outcomes.

5. **Geospatial Analysis**
   - Use Folium to map launch sites.
   - Explore geographical patterns and proximity to infrastructure.

6. **Interactive Dashboard**
   - Build a Plotly Dash application.
   - Allow users to explore launch records and landing outcomes.

7. **Predictive Analysis**
   - Train classification models.
   - Evaluate model performance using suitable classification metrics.
   - Compare model results and identify the best-performing approach.

### Repository Structure

```text
IBM-SpaceX-Capstone/
│
├── README.md
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_wrangling.ipynb
│   ├── 03_eda_visualization.ipynb
│   ├── 04_eda_sql.ipynb
│   ├── 05_folium_launch_sites.ipynb
│   └── 06_machine_learning_prediction.ipynb
│
├── dashboard/
│   └── spacex_dash_app.py
│
├── presentation/
│   └── spacex_capstone_presentation.pdf
│
└── requirements.txt
```

### Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run the dashboard, when its application file is complete:

```bash
python dashboard/spacex_dash_app.py
```

### Project Status

| Component | Status |
|---|---|
| SpaceX API data collection | Reported completed |
| Web scraping | Reported completed |
| Data wrangling | Needs source files/results |
| EDA visualizations | Pending verification |
| SQL analysis | Not completed |
| Folium map | Pending verification |
| Plotly Dash dashboard | Not completed |
| Classification models | Pending verification |
| Final presentation PDF | Pending |

### Expected Deliverables
- Data collection and analysis notebooks.
- SQL queries and results.
- EDA visualizations.
- Folium launch-site map.
- Plotly Dash dashboard.
- Machine learning classification results.
- Final PDF presentation.

### Important Note
This repository is a project structure and documentation starting point. Add the actual notebooks, datasets, analysis outputs, dashboard, and presentation before submitting it. Do not report illustrative or unverified results as completed course work.

### Acknowledgement
This project is based on the IBM Applied Data Science Capstone, which uses SpaceX Falcon 9 launch data to explore first-stage landing prediction.
