# 🏠 New York Airbnb Listings Case Study

> An end-to-end Data Analytics project that transforms raw Airbnb listing data into actionable business insights through data cleaning, exploratory data analysis (EDA), and an interactive Power BI dashboard.

---

## 📌 Project Overview

The New York Airbnb Listings Case Study analyzes **48,895 Airbnb listings** across New York City's five boroughs to uncover pricing trends, host behavior, room-type distribution, availability patterns, and neighborhood-level insights.

The project demonstrates a complete analytics workflow—from preparing messy data to building an interactive dashboard that helps stakeholders make data-driven decisions.

---

## 🎯 Business Objective

The primary objective of this project is to answer key business questions such as:

* Which borough generates the highest listing concentration?
* How do Airbnb prices vary across neighborhoods?
* Which room types dominate the market?
* Which hosts own the largest number of listings?
* How does listing availability vary throughout the year?
* What pricing patterns can help hosts maximize revenue?

These insights can assist:

* Airbnb Hosts
* Property Investors
* Market Analysts
* Business Decision Makers

---

# 📂 Project Structure

```
Project 2 - Newyork Airbnb Listings Case Study
│
├── Data Cleaning.ipynb
├── EDA.ipynb
├── Airbnb Listing Dashboard.pbix
├── Airbnb_Cleaned_Dataset.csv
├── nyc_airbnb.csv
├── Airbnb_Dashboard_BRD.docx
├── Learnings.txt
└── Airbnb Logo.png
```

---

# 📊 Dataset Information

| Feature              | Details                                           |
| -------------------- | ------------------------------------------------- |
| Total Listings       | 48,895                                            |
| Total Columns        | 17                                                |
| Boroughs             | Manhattan, Brooklyn, Queens, Bronx, Staten Island |
| Unique Neighborhoods | 221                                               |
| Unique Hosts         | 37,457                                            |

### Important Features

* Listing ID
* Host Name
* Borough
* Neighborhood
* Room Type
* Price
* Minimum Nights
* Number of Reviews
* Reviews Per Month
* Availability (365 Days)
* Last Review Date

---

# 🛠 Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* Power BI
* DAX

---

# 🧹 Data Cleaning

The raw dataset was cleaned before analysis by performing:

* Handling missing values
* Datatype conversion
* Date formatting
* Removing inconsistencies
* Creating helper columns
* Preparing data for Power BI
* Generating a cleaned dataset for visualization

Special handling was applied to missing review dates by introducing a flag column to distinguish unavailable dates during analysis.

---

# 📈 Exploratory Data Analysis

The EDA focused on discovering trends in:

* Borough-wise listing distribution
* Room type popularity
* Price distribution
* Availability patterns
* Review activity
* Host listing counts
* Neighborhood comparisons
* Outlier detection

Python visualizations were used to better understand market behavior before dashboard development.

---

# 📊 Power BI Dashboard

The interactive dashboard provides insights into:

* Overall Airbnb market overview
* Borough-wise analysis
* Neighborhood performance
* Room type distribution
* Pricing analysis
* Listing availability
* Host performance
* Interactive filtering and slicing

Users can explore the dashboard dynamically to compare boroughs, neighborhoods, and listing categories.

---

# 📌 Key Insights

Some important findings include:

* Manhattan contains the highest concentration of Airbnb listings.
* Entire homes/apartments are generally priced higher than private rooms.
* Listing prices vary significantly across neighborhoods.
* A small percentage of hosts manage multiple properties.
* Availability differs substantially across listing categories.
* Review activity highlights the most popular locations for short-term rentals.

---

# 💼 Business Value

This project helps stakeholders:

* Identify profitable neighborhoods
* Understand customer preferences
* Compare pricing across boroughs
* Evaluate host performance
* Discover investment opportunities
* Support data-driven business decisions

---

# 🚀 Project Workflow

```
Raw Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Feature Engineering
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Business Insights
      │
      ▼
Power BI Dashboard
      │
      ▼
Decision Making
```

---

# 📚 Skills Demonstrated

* Data Cleaning
* Data Wrangling
* Exploratory Data Analysis
* Data Visualization
* Dashboard Design
* Business Analysis
* Feature Engineering
* Storytelling with Data
* Power BI Development

---

# 📷 Dashboard Preview

> Add screenshots of your Power BI dashboard here.

Example:

```
images/dashboard-overview.png
images/borough-analysis.png
images/pricing-analysis.png
```

---

# 🔮 Future Improvements

* Add time-series trend analysis
* Integrate geospatial mapping
* Build predictive pricing models
* Deploy an interactive web dashboard
* Automate data refresh using Power BI Service

---

# 🤝 Contributing

Contributions, suggestions, and improvements are always welcome.

If you'd like to improve this project:

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Submit a Pull Request.

---

# 👨‍💻 Author

**Sam**

Aspiring Data Analyst passionate about transforming raw data into meaningful business insights through Python, SQL, and Power BI.

---

## ⭐ If you found this project helpful, consider giving it a Star on GitHub!
