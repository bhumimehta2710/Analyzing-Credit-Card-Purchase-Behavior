# 💳 Credit Card Purchase Behavior — Social Media & Consumer Decision Analysis

> **Does social media exposure drive credit card choice? A statistical deep-dive into 1,603 consumer observations**

![Tool](https://img.shields.io/badge/Tools-Excel%20%7C%20Statistical%20Analysis-217346?style=flat-square&logo=microsoftexcel)
![Course](https://img.shields.io/badge/Course-MGMT%204030%20Business%20Research-blueviolet?style=flat-square)
![Type](https://img.shields.io/badge/Type-Individual%20Project-blue?style=flat-square)

---

## 🧭 Executive Summary

This project investigates whether **social media exposure influences consumers' likelihood of selecting a dominant credit card** — using a dataset of 1,603 observations across 68 variables. The analysis combines descriptive statistics, platform-specific breakdowns, demographic profiling, and a Chi-Square hypothesis test to deliver a data-backed answer.

**Key finding:** Social media exposure shows a *small trend* toward dominant card selection, but the **Chi-Square test (χ²= 1.875, p = 0.39) found no statistically significant relationship** — disproving the hypothesis and revealing that card choice is driven by factors beyond social media alone.

---

## ❓ Hypothesis

> *"Respondents exposed to social media are more likely to choose the dominant card."*

**Result: Not supported.** The data showed a minor directional trend but no statistically meaningful correlation.

---

## 📊 Dataset

| Attribute | Detail |
|---|---|
| Source | Credit Card consumer survey dataset |
| Observations | **1,603** |
| Variables | **68** |
| Dependent Variable | `chosedom` — binary (1 = chose dominant card) |
| Key Independent Variables | `social_media_score`, `total_socialmediaexposure_score`, `socialmediaexposure_levels`, `age_group` |

---

## 🔧 Methodology

| Step | What Was Done |
|---|---|
| **Data Preparation** | Identified dependent (`chosedom`) and independent variables; structured for analysis |
| **Data Cleaning** | Removed blanks, duplicates, trimmed whitespace, handled missing values, identified outliers |
| **Descriptive Statistics** | Mean (6.59), Median (5), Std Dev (6.37), Skewness (1.63 — positively skewed) |
| **Card Choice Analysis** | Compared social media exposure between those who chose vs. didn't choose dominant card |
| **Platform Analysis** | Compared card choice rates across Facebook, Twitter, Instagram, Google, Email, Other |
| **Demographic Analysis** | Segmented exposure by age group and gender vs. card selection |
| **Hypothesis Testing** | Chi-Square test on `socialmediaexposure_levels` vs. `chosedom` |

---

## 🛠️ Skills Demonstrated

| Category | Skills |
|---|---|
| **Statistics** | Descriptive statistics, Chi-Square test, skewness interpretation, hypothesis testing |
| **Data Analysis** | Binary outcome analysis, segmentation, outlier detection, missing value handling |
| **Research Design** | Hypothesis formulation, variable selection, dependent/independent variable framing |
| **Business Analytics** | Platform-specific consumer insights, demographic profiling, marketing strategy derivation |
| **Tools** | Excel (data cleaning, analysis, charting) |

---

## 📈 Key Results & Insights

**Card Choice Split**

| Chose Dominant Card | Share |
|---|---|
| No | 52.76% |
| Yes | 47.24% |

> 💡 **Platform matter more than expected** — Facebook and Twitter showed stronger correlation with card selection than Instagram or Google. Email also outperformed social platforms in predictive strength.

> 💡 **Age is the clearest demographic signal** — the 21–29 age group showed the highest social media exposure for *both* card choices, confirming younger consumers are more socially influenced — but still split on card selection.

> 💡 **Gender ≠ card choice driver** — Males exhibited higher overall social media exposure, but no significant link between gender and which card was chosen. Other behavioral or product factors dominate.

> 💡 **The positive skew (1.63) is significant** — a large portion of respondents reported *zero* social media exposure, pulling the mean above the median and suggesting a bimodal consumer base (highly active vs. not engaged).

> 💡 **Chi-Square result (p = 0.39) kills the hypothesis** — with p well above 0.05, social media exposure level alone cannot predict dominant card selection with statistical confidence.

---

## 💼 Business Recommendations

Even though the hypothesis was rejected, the analysis surfaces actionable marketing intelligence:

- **Platform Priority** — Invest in Facebook, Twitter, and Email campaigns over Instagram for credit card marketing; these platforms correlate more closely with card selection behavior
- **Age-Targeted Campaigns** — Focus digital advertising spend on the 21–29 segment; highest social exposure and most receptive to digital-first marketing
- **Look Beyond Social Media** — Card-specific features (rewards, fees, limits), brand trust, and peer recommendations likely outweigh social exposure in purchase decisions; research should expand to include these variables
- **Gender Nuance** — Male users are more active on social media, but gender-specific messaging should be tested carefully since gender alone doesn't drive card choice

---

## 🔮 Next Steps

- [ ] Expand analysis to include non-social media variables (card benefits, income, credit score)
- [ ] Apply logistic regression to model probability of dominant card selection
- [ ] Test interaction effects between age and platform for more targeted insights
- [ ] Increase sample size for higher statistical power in hypothesis testing

---

*Submitted for MGMT 4030 – Business Research. Dataset: Credit Card consumer survey (1,603 observations).*
