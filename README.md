# 🍽️ Smart Food Waste Dashboard | Power BI

## 📊 Project Overview

The **Smart Food Waste Dashboard** is an interactive **Power BI data analytics project** designed to analyze food waste, food recovery, donations, pickups, NGOs, and beneficiaries.

The dashboard transforms food donation and waste-related data into meaningful **business insights and KPIs**, helping organizations understand how much food is being listed, delivered, recovered, wasted, and distributed to people in need.

> **Reduce Waste • Feed More • Save Tomorrow 🌱**

---

## 🎯 Project Objective

The main objective of this project is to build a centralized analytical dashboard that helps answer questions such as:

* How much food has been listed?
* How much food has been successfully delivered?
* What percentage of food is recovered?
* How much food is wasted or expired?
* Which food categories contribute the most to food waste?
* Which NGOs receive the most food?
* How many donors and NGOs are involved?
* How many people have been served?
* How successful are donation fulfillment and pickups?
* What are the monthly food listing and delivery trends?
* Where are the beneficiaries located?

---

## 🛠️ Tools & Technologies

| Technology               | Purpose                                             |
| ------------------------ | --------------------------------------------------- |
| **Power BI**             | Dashboard development & visualization               |
| **Power Query**          | Data cleaning & transformation                      |
| **DAX**                  | KPI and business metric calculations                |
| **Data Modeling**        | Connecting food, donation, NGO and beneficiary data |
| **Excel / Tabular Data** | Source data handling                                |

---

## 📌 Dashboard Pages

### 🏠 Home Page

The Home page provides an introductory interface for the dashboard.

**Highlights:**

* Smart Food Waste Dashboard branding
* Navigation to the analytical dashboard
* Food-waste-focused visual design
* Simple navigation experience

---

### 📈 Overview Dashboard

The main Overview page provides a complete summary of food waste and donation performance.

#### Key KPIs

The dashboard tracks the following important metrics:

* **Total Food Listed (KG)**
* **Delivered Food (KG)**
* **Total Donors**
* **Total NGOs**
* **Food Recovery Rate (%)**
* **Total People Served**
* **Food Waste Rate (%)**
* **Donation Fulfillment Rate (%)**
* **Pickup Success Rate (%)**
* **Average Delivery Time (Hours)**

---

## 📊 Dashboard Visualizations

### 1. Food Listing Status

A donut chart shows the distribution of food based on its current status.

This helps identify how much food is:

* Available
* Delivered
* Expired
* Waste-related
* Other defined statuses

---

### 2. Monthly Food Delivery Trend

A line chart tracks **Delivered Food KG by month**.

This helps identify:

* Growth or decline in food deliveries
* Seasonal patterns
* Monthly performance
* Changes in food recovery activity

---

### 3. Food Listed by Category

A bar chart compares the total quantity of food listed across different food categories.

This helps determine which categories contribute the highest volume of food.

---

### 4. Food Waste by Category

A 100% stacked bar chart analyzes food categories in relation to expired/wasted food.

This can help identify categories that require better:

* Storage
* Distribution
* Pickup planning
* Demand forecasting

---

### 5. NGO Food Distribution

A bar chart displays the amount of food received by different NGOs.

This helps understand:

* NGO contribution
* Distribution volume
* Partner performance
* Food allocation patterns

---

### 6. Delivered vs Expired Food

A clustered column chart compares:

**Delivered Food KG vs Expired Food KG**

over time.

This provides a clear view of whether food distribution is keeping pace with food expiration.

---

### 7. Beneficiary Location

A map visualization displays beneficiary locations using city-level information.

This helps understand the geographic distribution of people receiving food.

---

## 🎛️ Interactive Filters

The dashboard contains interactive slicers for:

### Food Category

Users can filter the dashboard according to individual food categories.

### Listing Date

Users can select a specific date or date range to analyze food listing activity.

These filters dynamically update the dashboard visuals and KPIs.

---

## 📐 Key Business Metrics

The dashboard includes several calculated KPIs.

### Total Food Listed

Measures the total quantity of food listed on the platform.

### Delivered Food

Measures the total quantity of food successfully delivered.

### Food Recovery Rate

Indicates the percentage of listed food successfully recovered/distributed.

### Food Waste Rate

Measures the percentage of food that becomes waste.

### Donation Fulfillment Rate

Measures how successfully available food donations are fulfilled.

### Pickup Success Rate

Measures the percentage of successful food pickups.

### Average Delivery Time

Measures the average time taken to deliver food.

### Total People Served

Measures the number of beneficiaries served through the food distribution process.

---

## 🧠 Business Questions Answered

This dashboard can support answers to questions such as:

1. What is the total quantity of food listed?
2. How much food has been successfully delivered?
3. What is the overall food recovery rate?
4. What percentage of food is wasted?
5. Which food category has the highest quantity?
6. Which food categories have the highest waste?
7. Which NGO receives the most food?
8. How has food delivery changed over time?
9. How much food is delivered compared with expired food?
10. How many donors are contributing?
11. How many NGOs are participating?
12. How many people have benefited?
13. How successful are food pickups?
14. How efficiently are donations being fulfilled?
15. What is the average delivery time?
16. Where are beneficiaries located?

---

## 🔄 Data Analysis Workflow

The project follows a typical data analytics workflow:

```text
Raw Data
   ↓
Data Cleaning
   ↓
Data Transformation
   ↓
Data Modeling
   ↓
DAX Measures
   ↓
KPI Development
   ↓
Interactive Visualizations
   ↓
Business Insights
   ↓
Decision Making
```

---

## 🧩 Data Model

The dashboard works with multiple business entities including:

* **Food Listings**
* **Donations**
* **NGOs**
* **Beneficiaries**
* **Measures / KPI calculations**

The model connects food listing, donation, NGO and beneficiary information to provide a consolidated view of the food distribution ecosystem.

---

## 📈 Key Insights

The dashboard is designed to help organizations identify:

### Food Waste

Understand the amount and percentage of food that is wasted or expires before successful distribution.

### Food Recovery

Measure how efficiently listed food is recovered and delivered to beneficiaries.

### Donation Performance

Track the effectiveness of food donations and fulfillment.

### NGO Performance

Identify NGOs receiving significant amounts of food and understand distribution patterns.

### Operational Efficiency

Monitor pickup success and average delivery time to identify operational bottlenecks.

### Category-Level Performance

Determine which food categories have high listing volumes and which categories experience higher waste.

---

## 💡 Business Impact

This dashboard can help food donation organizations:

* Reduce food waste
* Improve donation fulfillment
* Increase food recovery
* Improve pickup efficiency
* Optimize food distribution
* Identify high-waste food categories
* Improve NGO collaboration
* Track beneficiaries served
* Make data-driven operational decisions

---

## 🎨 Dashboard Design

The dashboard uses a food-waste-focused visual theme with:

* KPI cards
* Interactive charts
* Donut charts
* Bar charts
* Line charts
* Column charts
* Map visualization
* Slicers
* Navigation elements

The design emphasizes **clear KPIs, simple navigation, and actionable business insights**.

---

## 📷 Dashboard Preview

Add screenshots of your Power BI dashboard here.

Example:

```text
screenshots/
├── home.png
└── overview.png
```

Then add them to this README:

```markdown
## Dashboard Preview

![Home Dashboard](screenshots/home.png)

![Overview Dashboard](screenshots/overview.png)
```

---

## 🚀 How to Use

1. Download or clone this repository.
2. Open the `.pbix` file using **Microsoft Power BI Desktop**.
3. Refresh the data if the source dataset is available.
4. Navigate to the **Overview** page.
5. Use the **Food Category** and **Listing Date** filters.
6. Interact with the charts to explore food waste and donation performance.

---

## 📂 Project Structure

```text
Food-Waste-PowerBI/
│
├── Food_waste.pbix
├── README.md
│
└── screenshots/
    ├── home.png
    └── overview.png
```

---

## 📚 Skills Demonstrated

This project demonstrates practical experience in:

* Power BI Dashboard Development
* Data Cleaning
* Data Transformation
* Data Modeling
* DAX
* KPI Development
* Business Intelligence
* Data Visualization
* Interactive Reporting
* Trend Analysis
* Category Analysis
* Operational Analytics
* Business Problem Solving
* Data-Driven Decision Making

---

## 👨‍💻 Author

**Rahul Nayak**

Aspiring **Data Analyst / Business Intelligence Professional**

### Technical Skills

**Power BI • SQL • Excel • Python • DAX • Data Analytics • Data Visualization • Business Intelligence**

---

## ⭐ If You Like This Project

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

---

## 📄 License

This project is intended for **learning, portfolio, and educational purposes**.
