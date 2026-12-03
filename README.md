# 🏥 MedCore Hospital Management System — Power BI Analytics Solution

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Modeling](https://img.shields.io/badge/Data%20Model-Constellation%20Schema-3D7A80?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-27%2B%20Measures-0F172A?style=for-the-badge)
![Program](https://img.shields.io/badge/DEPI-Data%20Analytics%20Track-2563EB?style=for-the-badge)

## 📌 Project Overview
An end-to-end **Healthcare Intelligence & Hospital Management System** built in **Microsoft Power BI** under the **Digital Egypt Pioneers Initiative (DEPI)**. The solution consolidates fragmented hospital records across clinical, financial, pharmaceutical, and workforce operations into a unified **13-table Constellation Schema** with a modern **Glassmorphism UI**.

* **Total Admissions:** `45K` across `23K` unique patients (`59.8%` Elective vs. `40.2%` Emergency)
* **Total Billed Revenue:** `1.68bn` (`976.9M` Insurance Covered | `707.4M` Patient Payable)
* **Diagnostic Operations:** `63K` diagnostic tests (`187M` value) ordered by `50` active doctors
* **Pharmacy & Inventory:** `33M` total inventory value across `131K` units (`44` low-stock alerts)
* **Bed & Workforce Capacity:** `415` total beds (`65.1%` occupancy) managed by `207` medical staff

---

## 🖥️ Dashboard Showcase

### 🏠 Executive Home Portal
Central glassmorphism navigation hub with quick-access domain cards and a collapsible slide-out drawer menu.
![Home Page](Photos/Home%20Page.png)

---

### 1️⃣ Executive Overview & Admissions
Tracks multi-year admission volume (`45K`), unique patients (`23K`), average length of stay (`5.16` days), emergency admission share (`40.2%`), monthly trends, and top diagnoses led by **Stroke** (`2,300` cases).
![Executive Overview](Photos/Executive%20%26%20Operations%20Overview.png)

---

### 2️⃣ Financial & Revenue Performance
Evaluates billed revenue (`1.68bn`) by billing date (`USERELATIONSHIP`), insurance coverage (`976.9M` / `58%`), collection rate (`49.5%`), pending receivables (`851M` vs. `833M` paid), and charge breakdown led by **Room Charges** (`1,162.57M`).
![Financial & Billing](Photos/Financial%20%26%20Billing%20Analytics.png)

---

### 3️⃣ Medical Operations & Diagnostics
Monitors `63K` diagnostic tests (`187M` revenue), abnormal vs. normal result distribution (`50.3%` vs. `49.7%`), Pathology (`107M`) vs. Radiology (`80M`) split, top requested tests, and doctor-level diagnostic productivity.
![Clinical & Diagnostics](Photos/Clinical%2C%20Diagnostics%20%26%20Doctors.png)

---

### 4️⃣ Pharmacy & Drug Inventory
Tracks `33M` inventory valuation, `131K` current stock units, `8.51` days average prescription duration, `44` low-stock alerts (`17.6%` of `250` drugs), top prescribed medications, and therapeutic category demand led by **Analgesics** (`11.9K`).
![Pharmacy & Inventory](Photos/Pharmacy%20%26%20Drug%20Inventory.png)

---

### 5️⃣ Bed Management & Staff Operations
Monitors hospital capacity across `415` beds (`145` available, `65.1%` occupancy, `108.43` turnover rate) alongside workforce allocation across `207` staff (`100` Full-time vs. `107` Contract) by ward type, shift, and role.
![Beds & Staff Schedule](Photos/Beds%20%26%20Staff%20Schedule.png)

---

## 🏗️ Data Architecture & Modeling
* **Architecture:** Constellation Schema (`5` Fact Tables + `8` Dimension Tables)
* **Relationships:** `11` active one-to-many single-direction relationships + `2` inactive date relationships (`Bill_Date` and `Test_Date`) dynamically activated via `USERELATIONSHIP`
* **Data Preparation:** Multi-table merging in Power Query (`Bed + Room + Department`, `Staff_Schedule + Staff + Ward`, `Drug + Inventory + Supplier`), standardized IDs/dates, and a dedicated `Dim_Date` calendar table

![Project Infographic](Presentation%20Roadmap%20Infographic/MedCore%20Hospital%20Intelligence%20Infographic.png)

---

## 📂 Repository Contents
* `Hospitals.pbix` — Complete interactive Power BI report and data model
* `Hospital Data.mp4` — Video walkthrough of the interactive dashboard
* `DEPI_Presentation.pptx` — Final project presentation deck
* `Data Engineering & ModelingTechnical Documentation.pdf` — Schema & Power Query documentation
* `Power BI DAX Measures Reference Guide.pdf` — Categorized DAX formulas & KPI definitions
* `Power BI Dashboard Architecture & UX Blueprint.pdf` — Visual layout and design specifications
* `Row Data/` — Raw CSV source datasets (`19` tables)
* `Photos/` & `Icons/` — High-resolution dashboard screenshots and custom UI assets

---

## 👥 Project Team (DEPI)
* **Amr Ramadan** — Data Cleaning & Modeling
* **Sara Osama** — Data Cleaning & Modeling
* **Eman Soliman** — DAX & KPI Development
* **Esraa Elhaw** — DAX & KPI Development
* **Habiba Owida** — Dashboard Visualization
* **Hazem Ali** — Dashboard Visualization
* **Instructor:** Amr Suleiman
