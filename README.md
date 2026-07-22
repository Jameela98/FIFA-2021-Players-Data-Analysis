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

Coming soon...
