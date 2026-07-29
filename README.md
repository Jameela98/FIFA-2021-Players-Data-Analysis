# FIFA-2021-Players-Data-Analysis- Part One
## Data Understanding and Cleaning

## Project Overview

This project focuses on understanding and preparing a FIFA 2021 Players dataset for data analysis and visualization.

The goal of this first phase is to explore the raw dataset, identify data quality issues, clean and transform the data, and prepare a structured dataset that can be used for building an interactive Power BI Dashboard.

This project is divided into two parts:

- **Part One: Data Understanding and Cleaning**
  - Dataset exploration
  - Data cleaning
  - Data transformation
  - Preparing the final analytical dataset

- **Part Two: Data Dashboarding and Insights**
  - Building Power BI Dashboard
  - Creating KPIs and visualizations
  - Extracting business and sports insights


---

# Dataset Description

The dataset contains FIFA 2021 football players information, including player demographics, club information, contract details, financial values, and technical attributes.

The original dataset contains information about:

- Player identity and nationality
- Age and potential rating
- Club and contract information
- Player positions
- Physical attributes
- Market value and wages
- Player skills and performance attributes
- Attacking, defending, and goalkeeper statistics
- FIFA gameplay ratings


## Original Dataset Columns

The raw dataset included columns such as:

- Player Information:
  - ID
  - Name
  - LongName
  - Nationality
  - Age

- Performance Ratings:
  - OVA (Overall Rating)
  - POT (Potential)
  - BOV (Best Overall Rating)

- Club Information:
  - Club
  - Contract
  - Positions
  - Joined
  - Loan Date End

- Financial Information:
  - Value
  - Wage
  - Release Clause

- Player Attributes:
  - Attacking
  - Skill
  - Movement
  - Power
  - Mentality
  - Defending
  - Goalkeeping

- Gameplay Ratings:
  - PAC
  - SHO
  - PAS
  - DRI
  - DEF
  - PHY
  - W/F
  - SM
  - IR
  - Hits


---

# Data Cleaning Process

The cleaning process was performed using:

- Microsoft Excel
- Power Query


## Cleaning Steps

### 1. Removing Unnecessary Columns

Removed columns that were not required for analysis:

- ID
- Name
- Photo URL
- Player URL

The focus was kept on analytical attributes rather than identifiers.


---

### 2. Fixing Text Encoding Issues

Some player names contained incorrect characters due to encoding problems.

Example:

- Before:
 Kylian MbappÃ©

- After:
 Kylian Mbappé


---

### 3. Standardizing Column Names

Column names were improved to become clearer and more suitable for analysis.

Examples:

- Before:
  - â†“OVA

  - W/F

  - SM

  - A/W

  - D/W

   - IR



- After:

  - Overall Rating

  - Weak Foot

  - Skill Moves

  - Attacking Work Rate

  - Defensive Work Rate

  - International Reputation



---

### 4. Creating Contract Status Category

The original Contract column contained different formats:

Examples:


- Free

- Dec 31, 2021 On Loan

- 1998 ~ 2021



A new column was created:


**Contract Status**


with categories:

- Free Agent
- Loan
- Contracted


---

### 5. Converting Physical Measurements

The original dataset contained mixed units.

Examples:

- Height:

    187cm , 6'2"


- Weight:

  75kg , 165lbs


New standardized numerical columns were created:

- **Height_cm**
- **Weight_kg**



---

### 6. Converting Player Ratings

Columns containing symbols were transformed into numerical values.

Examples:

- Before:
  
  5 ★
  
  4 ★
  
  3 ★


- After:
  
  5
  
  4
  
  3


Applied to:

- Weak Foot
- Skill Moves
- International Reputation


---

### 7. Converting Hits Column

The `Hits` column contained values stored in a compact numeric format (e.g., K notation).

Examples:

- Before:
  
  1.6K

  3.2K

  771

- After:
  
  1600
  
  3200

  771

A new numerical column was created:


**Hits_Number** 



---

### 8. Converting Financial Columns

Financial columns contained currency symbols and abbreviations.

- Original:
  
   €103.5M

   €560K


Converted into numerical columns:


- Value_EUR
- Wage_EUR
- Release Clause_EUR


Examples:


€103.5M → 103500000

€560K → 560000



---

# Final Dataset Structure

After cleaning and transformation, the dataset contains:

- Player Information
- Nationality
- Age
- Overall Rating
- Potential
- Club
- Contract Information
- Positions
- Physical Measurements
- Financial Metrics
- Technical Attributes
- Gameplay Ratings


Additional analytical columns created:


- **Height_cm**
- **Weight_kg**
- **Hits_Number**
- **Value_EUR**
- **Wage_EUR**
- **Release Clause_EUR**



---

# Tools Used

## Microsoft Excel

Used for:

- Initial exploration
- Data review
- Dataset validation


## Power Query

Used for:

- Data transformation
- Creating calculated columns
- Cleaning inconsistent formats
- Standardizing numerical values


---

# Project Files

This repository contains:

- Original FIFA 2021 dataset `FIFA 21 clean_dataset.xlsx`
- Cleaned FIFA 2021 dataset `fifa21 raw data v2.csv`
- README documentation


---

# Next Step

## Part Two: Data Dashboarding and Insights

The cleaned dataset will be used to build a Power BI Dashboard including:

- Key Performance Indicators (KPIs)
- Player comparisons
- Club and nationality analysis
- Financial analysis
- Performance insights



---

# 📊 FIFA 2021 Players Analysis – Part 2: Dashboard & Business Insights

##  Project Overview

After completing the data cleaning and preparation phase, the cleaned FIFA 2021 dataset was imported into **Power BI** to build an interactive dashboard that explores player performance, market value, and scouting opportunities.

The dashboard was designed to answer business-oriented questions through interactive visualizations and KPIs, enabling users to gain meaningful insights rather than simply exploring raw data.

---


#  Dashboard Pages

## 1️⃣ Overview

Provides a high-level summary of the FIFA 2021 dataset through KPIs and player distributions.

### Key KPIs

- Total Players
- Number of Nationalities
- Average Overall Rating
- Median Market Value

### Visualizations

- Top 10 Players by Overall Rating
- Player Distribution by Position
- Average Overall Rating Distribution by Age
- Player Distribution by Preferred Foot

### Business Questions

- How many players are included in the dataset?
- How diverse is the dataset in terms of nationalities?
- What is the overall quality level of players?
- What is the typical market value of a FIFA player?
- Which playing positions have the largest player populations?
- How does player age relate to overall performance?
- What is the distribution of preferred foot among players?

---

## 2️⃣ Player Performance

Focuses on evaluating player performance and identifying high-potential players.

### Key KPIs

- Highest Overall Rating
- Highest Potential
- Average Potential
- Average Total Stats

### Visualizations

- Potential vs Age Analysis
- Potential vs Overall Rating Analysis
- Top 15 Nationalities by Average Potential
- Top 15 Positions by High Potential Players
- Top 10 Players by Total Stats

### Business Questions

- Does player age influence future potential?
- Do highly rated players always have high potential?
- Which positions contain the highest potential talent?
- Which countries produce players with stronger average potential?
- Which players have the highest overall technical attributes?

---

## 3️⃣ Market Analysis

Analyzes player market value and financial indicators.

### Key KPIs

- Total Market Value
- Average Market Value
- Average Wage
- Highest Release Clause

### Visualizations

- Top Clubs by Squad Market Value
- Top 15 Players by Market Value
- Market Value vs Overall Rating Analysis
- Average Market Value by Best Position

### Business Questions

- Are higher-rated players always more valuable?
- Which clubs own the most valuable squads?
- Which positions have the highest average market value?
- How strongly does player rating influence market value?

---

## 4️⃣ Scouting

Designed from a scouting perspective to identify promising young talents and future stars.

### Key KPIs

- Highest Potential
- Average Potential
- Young Talents
- Average Age

### Visualizations

- Market Value vs Potential Analysis
- Average Potential by Position
- Young Players Distribution by Age
- Top 15 Clubs by High Potential Players
- Top 15 Players by Potential

### Business Questions

- Which players have high potential but relatively low market value?
- Which clubs own the largest number of high-potential players?
- Which positions have the strongest future prospects?
- Which age groups contain the largest number of young talents?
- Which players should be prioritized by scouts?

---

#  Dashboard Features

- Interactive slicers
  - Club
  - Nationality
  - Preferred Foot
  - Best Position

- Cross-filtering between visuals

- Interactive Scatter Plots

- KPI Cards

- Business-oriented dashboard design

---

# 💡 Key Insights

- Player potential generally decreases as player age increases.
- Players with higher overall ratings usually have higher market values, although several exceptions indicate undervalued talent.
- Some clubs consistently possess a larger pool of high-potential players.
- Forward positions tend to have the highest average market values.
- Market value is influenced by more than overall rating, including player age and future potential.

---

#  Tools Used

- Microsoft Excel
- Power BI
- Power Query
- DAX
- GitHub

---

#  Skills Demonstrated

- Data Visualization
- Dashboard Design
- Business Intelligence
- Exploratory Data Analysis (EDA)
- KPI Development
- Interactive Reporting
- Data Storytelling

---


---

#  Repository Contents

This repository contains the following files:

- README.md
- fifa21 raw data v2.csv
- FIFA 21 clean_dataset.xlsx
- FIFA 2021 Players Dashboard.pbix

---

#  Dashboard Screenshots

### 1️⃣ Overview

![Overview](Images/Overview.png)

---

### 2️⃣ Player Performance

![Player Performance](Images/Player%20Performance.png)

---

### 3️⃣ Market Analysis

![Market Analysis](Images/Market%20Analysis.png)

---

### 4️⃣ Scouting

![Scouting](Images/Scouting.png)
