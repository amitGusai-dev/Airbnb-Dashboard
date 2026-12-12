# 🏠 Airbnb Listings & Reviews Analytics Dashboard

A dynamic, interactive Power BI data visualization report built to explore global Airbnb listings, city-wise pricing, host verification trust signals, and customer review patterns across major cities.

---

## 1. Short Description / Purpose

The **Airbnb Listings & Reviews Dashboard** is an end-to-end analytical Power BI report designed to analyze ~280,000 property listings and ~3.8 million customer reviews across international cities. The dashboard focuses on tracking listing growth over time, city-level concentration, Superhost bifurcation, pricing differences by room type, granular rating breakdowns, and monthly review seasonality. This report is built to help hospitality analysts, hosts, and business stakeholders understand supply trends, pricing drivers, and guest satisfaction factors.

---

## 2. Tech Stack

The dashboard was built using the following tools and technologies:

* 📊 **Power BI Desktop** – Main data visualization platform used for designing the 3-page interactive report.
* 🔄 **Power Query Editor** – Data inspection, transformation, and schema preparation layer for the raw CSV tables.
* 🧮 **DAX (Data Analysis Expressions)** – Used for calculated measures and calculated columns, including cumulative Pareto calculations, city ranking, Superhost True/False bifurcation, review frequency binning, and gradient conditional formatting.
* 🗂️ **Data Modeling** – Relational data model connecting the `Listings` table (Primary Key: `listing_id`) and `Reviews` table with Many-to-One (`*:1`) cardinality to enable accurate cross-filtering and aggregation.
* 📁 **File Format** – `.pbit` (Power BI Template) for sharing the report structure, model, and DAX logic, along with `.png` screenshots for GitHub previews.

---

## 3. Data Source

* **Source:** Maven Analytics (*Airbnb Listings & Reviews Dataset*)
* **Structure:** Two primary relational CSV tables (`Listings` and `Reviews`) accompanied by two data dictionary files:
  * **Listings Table (~280,000 rows):** Contains listing-level attributes including `listing_id`, city, room type (*Entire place, Private room, Hotel room, Shared room*), property type, nightly price, Superhost status (`host_is_superhost`), host verification/profile status, and detailed review ratings (*Accuracy, Cleanliness, Communication, Location, Value for Money*).
  * **Reviews Table (~3.8M rows):** Contains transactional review records including `review_id`, `listing_id`, `reviewer_id`, and review dates used for customer frequency and monthly seasonality analysis.

---

## 4. Features / Highlights

### • Business Problem
Hospitality marketplaces and property managers need clear visibility into how listing supply has changed over time, how pricing and Superhost presence vary across major cities, what trust signals hosts provide, and which specific experience factors lower overall guest ratings.

**Key questions answered by this dashboard:**
* How have new Airbnb listings grown or declined across different room types over time?
* Which cities hold the highest share of listings, and how are Superhosts distributed across them?
* How does average nightly pricing compare across cities and room types?
* Which cities lead or lag in overall ratings, and which specific rating categories score lowest?
* How frequently do customers leave reviews, how verified are hosts, and which months see peak seasonal demand?

---

### • Goal of the Dashboard
To transform raw Airbnb listings and reviews data into a clean, 3-page executive dashboard that enables stakeholders to evaluate market supply, compare city-level pricing and ratings, and uncover customer behavior and seasonal trends through interactive visuals and custom bookmarks.

---

### • Walkthrough of Key Visuals

#### **Page 1: Overview**
* **KPI Cards:** Displays high-level summary metrics including **Total Listings** (Count of `listing_id`), formatted with exact numbers, thousand separators, and clean visual titles.
* **New Listings Trend (Line Chart):** Tracks historical new listings over time segmented by room type (*Entire place, Private room, Hotel room, Shared room*), paired with inline analyst notes highlighting the post-2015 decline.
* **Property Type Breakdown:** Summarizes listing distribution across property types to highlight dominant accommodation formats.

#### **Page 2: City & Ratings Analysis**
* **Listings & Superhost Distribution by City (Line & Stacked Column Chart):** Ranks cities using custom DAX measures (`City Rank`, `Cumulative Listings`, and `Cumulative %`) while splitting listings into **Superhost** and **Non-Superhost** counts (built using explicit `TRUE`/`FALSE` DAX measures after auditing ~165 blank rows in the dataset).
* **Average Price by City & Room Type (Bar Chart):** Compares average nightly prices across cities and accommodation categories (such as Hotel rooms vs. Entire places).
* **Overall vs. Detailed City Ratings (Bookmark Toggle — Stacked Column Chart & Matrix):** Uses **Selection Groups** and **Bookmarks** linked to interactive icons (`Star` icon for Overall Rating and `Magnifying Glass` icon for Detailed Rating) so users can switch between city-level overall scores (with green gradient conditional formatting) and a detailed matrix showing *Accuracy, Cleanliness, Communication, Location,* and *Value for Money*.

#### **Page 3: Reviews, Host Trust & Seasonality**
* **Customer Review Frequency Distribution (Column Chart):** Displays the number of reviewers by review count (`1` to `6+` reviews) using calculated column binning to cleanly visualize distribution without horizontal scrollbars, while capturing extreme outliers (such as a single reviewer with 283 reviews).
* **Host Trust Factor Breakdown:** Shows the percentage split of hosts across verification tiers: *Verified & Profile*, *Verified & No Profile*, and *Not Verified & No Profile*.
* **Monthly Review Seasonality (Ribbon Chart):** Tracks the monthly percentage share of reviews across the **Top 5 Cities** to highlight seasonal shifts in travel demand.

---

### • Business Impact & Insights
* **Market Concentration & Pricing Drivers:** **Paris** leads in both total listings and review volume, with higher average pricing notably driven by hotel room listings.
* **City Rating Performance:** **Mexico City** and **Rio de Janeiro** rank as the highest-rated cities overall, while **Hong Kong** and **Istanbul** record the lowest average ratings.
* **Service Quality Bottlenecks:** Granular matrix analysis reveals that **Cleanliness** and **Value for Money** consistently receive the lowest scores across cities, whereas **Communication** scores the highest.
* **Customer Review Behavior:** The vast majority of guests write **only one review**, showing a sharp drop-off in repeat review frequency alongside rare high-frequency outliers.
* **High Host Verification Trust:** Over **two-thirds (66.9%)** of Airbnb hosts are fully verified with profile information, and nearly all hosts display at least one trust signal.
* **Peak Travel Seasonality:** **Paris** and **Rome** dominate global review share from **April to August**, driven by the peak summer holiday travel season.

---

## 5. Screenshots / Demos

### Page 1: Overview Dashboard
![Overview Dashboard](https://github.com/amitGusai-dev/Airbnb-Dashboard/blob/main/airbnb-overview-page.png)

### Page 2: City & Ratings Analysis
![City and Ratings Dashboard](https://github.com/amitGusai-dev/Airbnb-Dashboard/blob/main/ratings-page.png)

### Page 3: Reviews, Host Trust & Seasonality
![Reviews and Seasonality Dashboard](https://github.com/amitGusai-dev/Airbnb-Dashboard/blob/main/reviews-page.png)

---

## 📁 Repository Files & How to View
* **`Airbnb_Dashboard.pbit`** – Power BI Template file containing the data model, Power Query transformations, DAX measures, bookmarks, and report visuals. *(Open in Power BI Desktop and connect the Maven Analytics `Listings` and `Reviews` CSV files to load the full dataset).*
* **Dashboard Screenshots (`.png`)** – High-resolution previews of all three report pages and the data model.
