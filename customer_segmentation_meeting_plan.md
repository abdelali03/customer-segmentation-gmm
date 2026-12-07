# Customer Segmentation – Feature Engineering & GMM Experiments

**Project:** Customer Segmentation using Gaussian Mixture Models (GMM) and Expectation-Maximization (EM)  
**Dataset under consideration:** Customer Personality Analysis  
**Meeting date:** November 27, 2026  
**Phase 1:** November 27 – December 3, 2026  
**Project deadline:** December 25, 2026

---

## 1. Dataset: Customer Personality Analysis

The dataset contains **2,240 customers** and includes several types of customer information.

| Category         | Available features                                                                                |
| ---------------- | ------------------------------------------------------------------------------------------------- |
| **Demographics** | `Income`, `Year_Birth`, `Education`, `Marital_Status`, `Kidhome`, `Teenhome`                      |
| **Spending**     | `MntWines`, `MntFruits`, `MntMeatProducts`, `MntFishProducts`, `MntSweetProducts`, `MntGoldProds` |
| **Purchasing**   | `NumWebPurchases`, `NumCatalogPurchases`, `NumStorePurchases`, `NumDealsPurchases`                |
| **Activity**     | `Recency`, `NumWebVisitsMonth`, `Dt_Customer`                                                     |
| **Marketing**    | `AcceptedCmp1`–`AcceptedCmp5`, `Response`, `Complain`                                             |

**Discussion:** Confirm the dataset choice. If we change from the originally approved Wholesale Customers dataset, we should inform the professor.

## 2. Feature Engineering – New Features We Could Create

| New feature           | Calculation                             | Meaning                                    |
| --------------------- | --------------------------------------- | ------------------------------------------ |
| `TotalSpending`       | Sum of all six product spending columns | Overall customer value                     |
| `TotalPurchases`      | Web + Catalog + Store purchases         | Number of recorded purchases               |
| `OnlineShare`         | Web purchases / TotalPurchases          | Online shopping preference                 |
| `CatalogShare`        | Catalog purchases / TotalPurchases      | Catalog shopping preference                |
| `DiscountShare`       | Deals purchases / TotalPurchases        | Relative frequency of deal purchases       |
| `AvgSpendPerPurchase` | TotalSpending / TotalPurchases          | Average spending per recorded purchase     |
| `Age`                 | Historical reference year − Year_Birth  | Approximate age at the time of the dataset |
| `ChildrenCount`       | Kidhome + Teenhome                      | Number of children and teenagers at home   |
| `CustomerTenure`      | Historical reference date − Dt_Customer | Length of customer relationship            |
| `WineShare`           | Wine spending / TotalSpending           | Wine spending preference                   |
| `MeatShare`           | Meat spending / TotalSpending           | Meat spending preference                   |

**Data preparation considerations:**

- Check and handle missing values, duplicates, unrealistic values, and outliers.
- Handle zero denominators before creating ratio features.
- Inspect distributions and correlations; some features may require transformations and scaling.
- Agree on common definitions for shared features such as `TotalSpending` and `TotalPurchases`.
- Keep customer identifiers for matching records, but do not use them as numerical GMM features.
- These are **features**, not class labels: GMM is an unsupervised learning method.

---

## 3. Today's Meeting – GMM Experiment Ideas

### GMM 1 – Customer Value & Activity

**Features:** `TotalSpending`, `TotalPurchases`, `Recency`

**Goal:** Discover customer groups based on spending, purchasing frequency, and activity.

**Questions:**

- Which customers spend the most?
- Are frequent buyers also high spenders?
- Can we distinguish active and less active customer groups?

### GMM 2 – Shopping Channel Preferences

**Features:** `TotalSpending`, `TotalPurchases`, `Recency`, `OnlineShare`, `CatalogShare`

**Goal:** Discover differences in online, catalog, and store shopping behavior.

**Questions:**

- Are some customers more online-oriented than others?
- Do similarly valuable customers prefer different purchasing channels?

### GMM 3 – Product Preferences

**Features:** `TotalSpending`, `TotalPurchases`, `Recency`, `WineShare`, `MeatShare`

**Goal:** Discover customer segments with different product preferences.

**Questions:**

- Can we identify customers who spend relatively more on wine or meat?
- Do product preferences reveal differences beyond total spending?

### Alternative GMM – Demographics & Behavior

**Features:** `TotalSpending`, `TotalPurchases`, `Recency`, `Income`, `Age`

**Goal:** Investigate whether demographic information changes customer segmentation.

**Questions:**

- Does income help distinguish customer groups?
- How do age and spending behavior relate to the resulting segments?

### Assign Experiments

| Team member | Selected experiment |
| ----------- | ------------------- |
| Student 1   | GMM1: Stelli Stelli |
| Student 2   | GMM4: Azim          |
| Student 3   | GMM2-3: Ali         |

**Decision for today:** Choose three experiments. Each student independently prepares the data and features for their selected experiment. **No GMM training this week.**

---

## 4. Collaboration Agreement

- Use the **same dataset** and **shared GitHub repository**.
- Each student works in their **own branch and/or notebook**.
- Use **consistent feature definitions** and agree on how to handle excluded customer rows.
- Share findings, problems, and questions on **Discord**.
- Document data-cleaning and feature-engineering decisions.
- Bring questions about training and evaluation to next week's meeting.

---

## 5. Phase 1 – Individual Work (Nov 27 – Dec 3)

**Goal:** Prepare the dataset and features needed for each student's chosen GMM experiment.

### Task 1 – Understand the Data

- Explore the available columns.
- Identify features relevant to your chosen GMM.
- Understand what each selected feature represents.

### Task 2 – Explore Data Quality

- Check for missing values and duplicates.
- Identify unrealistic values and outliers.
- Decide how data-quality issues should be handled; document the reasoning.

### Task 3 – Perform Feature Engineering

- Calculate the engineered features required by your experiment.
- Examples: `TotalSpending`, `TotalPurchases`, `OnlineShare`, `WineShare`, `Age`.
- Handle missing values and division by zero where necessary.

### Task 4 – Explore Selected Features

- Analyze feature distributions and correlations.
- Create a few useful visualizations.
- Identify strongly skewed variables and differences in scale.

### Task 5 – Prepare Features for GMM

- Create a clean feature table with the selected columns.
- Identify possible transformations and scaling methods.
- Document why each feature was selected.
- **Do not train the GMM yet.**

## 6. What Each Member Should Bring to the Next Meeting

- A short explanation of their chosen GMM idea and objective.
- A list of selected original and engineered features.
- A cleaned, prepared feature table.
- A few exploratory plots and observations.
- Notes about cleaning choices, transformations, and unresolved questions.

## 7. Next Meeting – December 3: Training & Evaluation

We will discuss **how** to train and compare our models, including:

- Shared approach to preprocessing, transformations, and scaling.
- GMM training with scikit-learn and EM.
- Choosing the number of Gaussian components.
- Comparing covariance types (`full`, `diag`).
- BIC-based model selection within each feature set.
- Cluster interpretation, stability, and visualizations.
- How to compare insights across the three experiments.

**Expected outcome:** All three students are ready to start training their own GMM experiments after the meeting.
