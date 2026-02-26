# 🧪 A/B Testing Project — International Online Store  

This project analyzes two **A/B tests** conducted by an international online store, focusing on understanding the impact of changes in the user conversion funnel.  

One of the tests (`recommender_system_test`) was **started but later abandoned by the previous analyst**, while the other (`interface_eu_test`) continued and was analyzed in greater depth.  

---

## 🧩 Conducted Tests  

### 1. `recommender_system_test` (abandoned test)  
- **Objective:** evaluate the impact of introducing an **improved recommendation system**.  
- **Groups:**  
  - A (control)  
  - B (test group)  
- **Period:**  
  - Start: 07-12-2020  
  - New user acquisition until: 21-12-2020  
  - End: 01-01-2021  
- **Audience:** 15% of new users from the EU region  
- **Success Metric:**  
  - At least **+10% increase in each funnel stage**:  
    - Product view (`product_page`)  
    - Add to cart (`product_cart`)  
    - Purchase (`purchase`)  
- **Expected sample size:** ~6,000 participants  

### 2. `interface_eu_test` (active test)  
- **Objective:** evaluate **UI/UX changes** aimed at users from the European Union (EU).  
- **Groups:**  
  - A (control)  
  - B (test group)  
- **Audience:** exclusively **EU users**.  

---

## 📊 Dataset Description  

The data used in this project are available in the `/datasets/` directory:  

1. **`ab_project_marketing_events_us.csv`** — marketing event calendar for 2020  
   - `name` — event name  
   - `regions` — campaign regions  
   - `start_dt`, `finish_dt` — event period  

2. **`final_ab_new_users_upd_us.csv`** — new users registered (07–21 Dec 2020)  
   - `user_id` — unique identifier  
   - `first_date` — registration date  
   - `region` — user region  
   - `device` — registration device  

3. **`final_ab_events_upd_us.csv`** — user events (07-12-2020 to 01-01-2021)  
   - `user_id` — unique identifier  
   - `event_dt` — event date and time  
   - `event_name` — event type (`product_page`, `product_cart`, `purchase`)  
   - `details` — additional information (e.g., purchase amount in USD)  

4. **`final_ab_participants_upd_us.csv`** — experiment participants  
   - `user_id` — unique identifier  
   - `ab_test` — test name (`recommender_system_test` or `interface_eu_test`)  
   - `group` — group A or B  

---

## 🚀 Analysis Steps  

1. **Define the objectives**  
   - Identify whether the changes in the recommendation system or the interface affect conversion.  

2. **Data preprocessing**  
   - Cleaning, merging, and validating consistency.  

3. **Exploratory Data Analysis (EDA)**  
   - Distribution of participants by group and region.  
   - Distribution of events by user and by date.  
   - Identification of data characteristics that could impact test validity.  

4. **A/B Test Evaluation**  
   - Apply **z-tests** to verify statistical significance.  

5. **Business Conclusions and Recommendations**  

---

## 📈 Expected Results  

- Verify whether **Group B outperforms Group A** in conversion rates.  
- Assess if the goal of **+10% improvement at each stage** was achieved in the `recommender_system_test`.  
- Determine the effectiveness of the `interface_eu_test` among EU users.  
- Provide **recommendations on whether the tested changes should be implemented**.  

---
