# Sydney Beach Water Quality Analysis
This project analyzes water quality and environmental data for Sydney beaches, focusing on factors affecting swim site safety and conditions.


## Project Structure
- `SydneyBeachWaterQuality.ipynb`: Main Jupyter notebook for data loading, cleaning, merging, analysis, and modeling.
- `data/`: Folder containing all raw CSV data files:
    - `water_quality.csv`: Main water quality dataset.
    - `min_temp/`: Daily minimum temperature data per beach (CSV).
    - `max_temp/`: Daily maximum temperature data per beach (CSV).
    - `rainfall/`: Daily rainfall data per beach (CSV).
    - `solar_exposure/`: Daily solar exposure data per beach (CSV).
    - `WaterCourseLevel_mean/`: Water course level data per beach (CSV).
    - `WaterCourseDischarge_mean/`: Water course discharge data per beach (CSV).
- `readme.md`: Project documentation and instructions.

## Main Features
- Merges water quality with weather and water course data for each swim site and date.
- Cleans and preprocesses data (e.g., removes outliers in temperature).
- Visualizes relationships (e.g., temperature vs. log-transformed Enterococci).
- Investigates anomalies and consistency in location data.

## Usage
1. Open `SydneyBeachWaterQuality.ipynb` in Jupyter or VS Code.
2. Run cells to load, merge, and analyze the data.
3. Adjust file paths if necessary for your environment.

## Requirements
- Python: 3.9.6
- Pandas: 2.2.2
- NumPy: 1.26.4
- Matplotlib: 3.8.4
- Seaborn: 0.13.2
- Scikit-learn: 1.6.1
- SciPy: 1.13.0
- Joblib: 1.4.2
- CSV data files in the specified folders

---

For more details, see the notebook: [SydneyBeachWaterQuality.ipynb](SydneyBeachWaterQuality.ipynb)


