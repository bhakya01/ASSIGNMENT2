## 🧹 Data Cleaning

### 🔹 Handling Missing Values

#### Remove Rows with Missing Prices

* Selected the dataset.
* Navigated to **Data → Filter**.
* Filtered the **Price** column to display **(Blanks)**.
* Removed rows containing missing price values when required.

---

### Fill Missing Prices with the Average

Used the following Excel formula to replace blank prices with the average value.

```excel
=IF(ISBLANK(E2),AVERAGE($E$2:$E$35),E2)
```

> **Note:** For most datasets, filling missing prices with the **median** is preferred because it is less affected by extreme values (outliers).

---

### Fill Missing Categories

Created a new category named **"MISSING"** for blank category values.

```excel
=IF(ISBLANK(G2),"MISSING",G2)
```

This approach preserves records while making missing categories easy to identify during analysis.

---

## 🔹 Correct Inconsistent Data

### Standardize Product Names

* Selected the **Product Name** column.
* Applied **Proper Case** formatting to standardize capitalization.

**Navigation**

```text
Right-click Column → Transform → Format → Capitalize Each Word
```

---

### Correct Spelling Errors

Used **Replace Values** to fix inconsistent category names.

**Navigation**

```text
Right-click Column → Replace Values
```

Example:

| Find Value  | Replace With |
| ----------- | ------------ |
| Electroncsc | Electronic   |

---

### Standardize Text Formatting

Applied **Proper Case** formatting to ensure consistent text values throughout the **Product Name** column.

---

## ✅ Cleaning Summary

The dataset was cleaned by:

* Removing or identifying rows with missing prices.
* Replacing blank prices using the average value.
* Assigning **"MISSING"** to blank category values.
* Standardizing capitalization using **Proper Case**.
* Correcting spelling mistakes with **Replace Values**.
* Ensuring consistent formatting across product and category fields.

These cleaning steps improve data quality and ensure more accurate reporting and analysis.


