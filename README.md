# 📊 Flipkart Customer Service Analysis — NextLeap DAF Milestone 1

> **Data Analysis Fundamentals | NextLeap Program**  
> Analyzing customer call data to uncover insights into Flipkart's customer service operations and their impact on customer retention.

---

## 📌 Project Overview

Flipkart, one of India's leading e-commerce platforms, has observed a decline in customer retention rates. This project analyzes customer call data to identify specific issues within customer service operations that may be affecting customer satisfaction and retention.

**Business Question:** How does customer service performance impact customer retention at Flipkart?

---

## 📁 Repository Structure

```
flipkart-customer-service-analysis/
│
├── README.md                          ← You are here
├── _DAF__-_Flipkart_Mileestone_1.xlsx ← Raw dataset (customer call data)
└── DAF_Milestone_1.docx               ← Milestone 1 submission (Metrics & Hypotheses)
```

---

## 🗂️ Dataset Description

**File:** `_DAF__-_Flipkart_Mileestone_1.xlsx`

The dataset contains customer call records with the following columns:

| Column | Description |
|---|---|
| `id` | Unique customer call identifier |
| `customer_name` | Name of the customer |
| `gender` | Customer gender (m/f) |
| `sentiment` | Customer sentiment (Very Positive, Positive, Neutral, Negative, Very Negative) |
| `csat_score` | Customer Satisfaction Score (0–10) |
| `call_timestamp` | Date of the call |
| `reason` | Reason for the call (Billing Question, Payments, Service Outage) |
| `city` | Customer's city |
| `state` | Customer's state |
| `channel` | Contact channel (Call-Center, Chatbot, Email, Web) |
| `response_time` | SLA compliance (Within SLA, Below SLA, Above SLA) |
| `call_duration_in_minutes` | Duration of the call in minutes |
| `call_center` | Call center location (Delhi, Mumbai, Chennai, Kolkata) |

---

## ✅ Checkpoint 1 — Metrics & Hypotheses

**File:** `DAF_Milestone_1.docx`

### 🔁 User Journey

```
Customer opens Flipkart app
      ↓
Searches & purchases product
      ↓
Faces issue with product/order
      ↓
Contacts Flipkart customer care
      ↓
Support responds (Call / Email / Chatbot)
      ↓
Issue resolved? → Yes → Customer gives feedback (CSAT)
                → No  → Customer tries again or churns
```

### 📐 Metric Tree

```
Customer Retention
│
├── Churn Rate
│   └── Lost Customers = Total Customers × (1 – CSAT/100)
│
└── CSAT Score (0–10)
    ├── Sentiment (customer attitude)
    ├── Response Time (Within / Below / Above SLA)
    ├── Call Duration (resolution speed)
    └── Channel (Call-Center / Chatbot / Email / Web)
```

### 📏 Key Metrics

| Metric | Definition |
|---|---|
| **Customer Retention Rate** | `(Customers at End – New Customers) / Customers at Start` |
| **CSAT Score** | Customer Satisfaction Score on a scale of 0–10 |
| **Sentiment** | Customer's expressed feeling about their support interaction |
| **Response Time (SLA)** | Whether support responded within the agreed time limit |
| **Call Duration** | Time taken to resolve a customer's issue |

### 💡 Hypotheses

1. **H1 — Response Time → CSAT:** Reducing average response time (moving from Above SLA to Within SLA) will improve CSAT scores and customer retention.
   - *Relevant columns:* `response_time`, `csat_score`

2. **H2 — Sentiment → Retention:** Customers with Negative or Very Negative sentiment are more likely to churn. Improving service quality to shift sentiment toward Positive will increase retention.
   - *Relevant columns:* `sentiment`, `csat_score`

3. **H3 — Call Duration → CSAT:** Shorter call durations (faster resolution) correlate with higher CSAT scores.
   - *Relevant columns:* `call_duration_in_minutes`, `csat_score`

---

## 🗺️ Project Roadmap

| Checkpoint | Status | Description |
|---|---|---|
| ✅ Checkpoint 1 | **Completed** | Business context, Metric Tree, Hypotheses |
| 🔄 Checkpoint 2 | In Progress | EDA — Descriptive stats, Correlation, Pivot Tables, Charts |
| ⏳ Checkpoint 3 | Upcoming | Interactive Dashboard + Final Presentation |

---

## 🛠️ Tools Used

- **Microsoft Excel** — Data cleaning, EDA, Pivot Tables, Visualizations, Dashboard
- **GitHub** — Version control and project submission

---

## 📬 Submission

**Program:** NextLeap — Data Analysis Fundamentals (DAF)  
**Deadline:** 5th June 2026

---

*Done is better than perfect. ✨*
