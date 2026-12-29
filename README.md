
# Hotel Operations Analysis

## Project Overview

This project analyzes hotel booking data to understand booking
patterns, cancellation behavior, guest preferences, pricing,
and revenue performance.

The objective is to generate actionable business insights that
support hotel operations and strategic decision-making.

## Dataset

- Source: [Hotel Booking Demand - Kaggle](https://www.kaggle.com/jessemostipak/hotel-booking-demand)
- Total Records: 119,390
- Original Features: 32
- Period: July 2015 to August 2017

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Jupyter Notebook
- VS Code

## Analysis Performed

- Data cleaning and preprocessing
- Exploratory data analysis
- Booking and cancellation analysis
- Revenue and ADR analysis
- Customer segmentation
- Seasonal trend analysis
- Correlation analysis
- Logistic regression
- Multiple linear regression

The project covers 25 analytical questions across basic,
intermediate, and advanced levels.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Bookings | 119,390 |
| Canceled Bookings | 44,224 |
| Cancellation Rate | 37.04% |
| Average Lead Time | 104.01 days |
| Average Daily Rate | 101.83 |
| Average Completed Stay | 3.39 nights |
| Estimated Revenue | 25,996,260.41 |

## Key Findings

- City Hotel accounts for the majority of bookings.
- City Hotel has a higher cancellation rate (41.73%) than
  Resort Hotel (27.76%).
- August records the highest booking volume and estimated revenue.
- Longer booking lead times are associated with higher
  cancellation rates.
- Online Travel Agencies represent the largest market segment.
- Room Type A is the most frequently reserved room type.

## Business Recommendations

- Implement targeted confirmation reminders for high-risk bookings.
- Optimize staffing and resource allocation during peak months.
- Review pricing strategies across market segments.
- Improve guest services through special request management.
- Align room availability with booking demand.

## Limitations

Revenue figures are estimates rather than actual accounting revenue.
Occupancy rates cannot be calculated without room inventory.
Regression results represent statistical associations, not causation.

## Project Files

- [Analysis Notebook](EDA02.ipynb)
- [Detailed Final Report](EDA02%20-%20Final%20Report.docx)

## How to Run

1. Download the dataset from the Kaggle link above.
2. Place hotel_bookings.csv in the same folder as the notebook.
3. Install the required dependencies:

   pip install pandas numpy matplotlib seaborn statsmodels ipykernel

4. Open EDA02.ipynb in Jupyter Notebook or VS Code.
5. Run all cells.

## Author

**Sudakshina Maitra**

Data Analytics Portfolio Project — EDA02
