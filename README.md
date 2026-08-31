# Car_Market_Analysis
Car Market Trends Analysis with CarDekho

## About the project

This project is an exploratory data analysis of a used-vehicle dataset from CarDekho. The main purpose was to understand the vehicles in the dataset, their selling prices, and some of the factors related to vehicle depreciation.

I used Python and Pandas for the analysis and Matplotlib/Seaborn for the visualizations. The analysis is done in a Jupyter Notebook and covers 25 questions related to the dataset.

## Dataset

The dataset contains 301 records with information such as:

- Car/vehicle name
- Manufacturing year
- Selling price
- Present price
- Kilometres driven
- Fuel type
- Seller type
- Transmission
- Number of previous owners

Two additional columns were created during the analysis:

- `Depreciation_Pct` – percentage difference between present price and selling price
- `Car_Age` – vehicle age calculated using 2020 as the reference year

The dataset contains both cars and two-wheelers.

## Tools and libraries used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## What I worked on

The notebook answers 25 questions, starting with basic data checks and moving into price, depreciation, bike and car analysis.

### Basic dataset analysis

1. Manufacturing year range
2. Lowest selling price
3. Highest selling price
4. Total number of records
5. Missing values
6. Number of unique vehicle models
7. Most listed vehicle
8. CNG vehicles
9. Vehicles sold by individual sellers
10. Automatic transmission vehicles
11. Single-owner vehicles

### Depreciation analysis

12. Most and least depreciated vehicles
13. Brands with lower depreciation
14. Factors related to depreciation
15. Relationship between selling price, vehicle age and kilometres driven
16. Vehicles manufactured after 2014

### Two-wheeler analysis

17. Filtering the dataset to two-wheelers
18. Oldest bike
19. Newest bike
20. Most listed bike
21. A two-wheeler deal with unusually low depreciation

### Car analysis

22. Filtering the dataset to cars
23. Oldest car
24. Newest car
25. A car deal with unusually low depreciation

## Some results

A few interesting findings from the analysis:

- The dataset has **301 records**.
- Vehicles range from **2003 to 2018**.
- There are **98 unique vehicle models**.
- **City** is the most listed vehicle, with **26 listings**.
- There are **200 cars** and **101 two-wheelers**.
- Only **2 CNG vehicles** are present in the dataset.
- There are **40 automatic transmission** vehicles.
- **290 records** are first-owner vehicles.
- The lowest selling price is **₹0.10 Lakh** for a **Bajaj Pulsar 150 (2006)**.
- The highest selling price is **₹35 Lakh** for a **Land Cruiser (2010)**.

### Depreciation

The analysis shows that vehicle age has the strongest relationship with depreciation.

- Car age correlation with depreciation: **0.85**
- Kilometres driven correlation with depreciation: **0.51**
- Owner count correlation with depreciation: **0.22**

Among the brand groups analysed, **Royal Enfield** and **Hyundai** had the lowest average depreciation, while **Toyota** had the highest average depreciation in this dataset.

### Two-wheelers

There are **101 two-wheeler records**.

- Oldest bike: **Hero Super Splendor (2005)**
- Newest bike: **UM Renegade Mojave (2017)**
- Most listed bike: **Royal Enfield Classic 350 (7 listings)**

One interesting example was a **2017 Bajaj Avenger 220** with only **5.3% depreciation**. It had travelled just 1,300 km and had one owner.

### Cars

There are **200 car records**.

- Oldest car: **800 (2003)**
- Newest car: **Vitara Brezza (2018)**

A notable example was a **2016 Corolla Altis**, which had a selling price of ₹14.73 Lakh against a present price of ₹14.89 Lakh, resulting in only about **1.1% depreciation**. It had 23,000 km on the odometer and one owner.

## Project structure

```text
Car-Market-Analysis/
│
├── Car_Market_analysis.ipynb
├── Cars_data.csv
├── README.md
└── Project_Presentation.pptx
