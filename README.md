
# Addis Ababa Retail Location Opportunity Analysis

## Course
MSc Data Science – DASC6012 (Machine Learning)

## Project Overview
This project analyzes the spatial distribution of retail businesses in Addis Ababa, Ethiopia, to identify potential retail location opportunities and areas with relatively low retail supply.

## Objectives
- Explore the spatial distribution of retail businesses.
- Identify retail business clusters using K-Means and DBSCAN.
- Analyze retail supply across geographic grid cells.
- Identify potential retail supply gaps.

## Dataset
The project uses publicly available OpenStreetMap data.

- Total retail records: 1,497
- Retail categories: 95
- Geometry types: 1,417 Points and 80 Polygons
- Coordinate reference system: EPSG:4326

## Methodology
1. Data collection
2. Data exploration
3. Data cleaning and preprocessing
4. Spatial data analysis
5. K-Means clustering
6. DBSCAN clustering
7. Retail supply gap analysis
8. Model evaluation and comparison

## Model Results

### K-Means
- Number of clusters: 5
- Silhouette score: 0.4291
- Davies-Bouldin index: 0.7253
- Calinski-Harabasz index: 1256.1693

### DBSCAN
- Epsilon: 1,500 meters
- Number of clusters: 2
- Noise points: 37 (2.47%)
- Silhouette score: 0.5045
- Davies-Bouldin index: 0.3993
- Calinski-Harabasz index: 66.5276

Note: DBSCAN evaluation excludes noise points, so its metrics should not be directly compared with K-Means metrics calculated using all records.

## Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- GeoPandas
- Scikit-learn
- Matplotlib
- Seaborn
- Folium

## Limitations
The analysis identifies potential retail supply gaps based on the available business-location data. It does not directly measure customer demand, purchasing power, revenue, or business profitability.

## Data Source
OpenStreetMap contributors: https://www.openstreetmap.org/copyright

## Author

**Yohannis Abebe**  
Data Science Student, AASTU (MSc)
