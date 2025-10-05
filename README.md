# 🌍 UN Comtrade Insights: A Data-Driven Exploration of Global Trade  
*Analyzing 8 Million International Trade Records (1988–2022) to Uncover Global Economic Trends.*

---

## 📖 Project Overview
This project provides a data-driven exploration of **over 8 million international trade records** obtained from the **United Nations Comtrade Database**.  
It focuses on understanding **global trade dynamics**, uncovering **patterns in import/export trends**, and highlighting the **economic significance** of major trading nations and commodity categories.

Using **Python (Pandas, Matplotlib, Seaborn)**, this analysis demonstrates how large-scale trade data can reveal long-term economic growth, market shifts, and crisis impacts — such as the **2009 global financial crisis**.

---

## 🗂️ Dataset Information
- **Source:** [United Nations Comtrade Database](https://comtradeplus.un.org/)  
- **Years Covered:** 1988 – 2022  
- **Dataset Size:** ~8 million rows  
- **Countries Included:** Over 200  
- **Trade Flow:** Imports and Exports  

**Columns Overview:**
| Column | Description |
|---------|-------------|
| `country_or_area` | Reporting country |
| `year` | Trade year |
| `comm_code` | Commodity code |
| `commodity` | Product description |
| `flow` | Import or Export |
| `trade_usd` | Trade value (USD) |
| `weight_kg`, `quantity`, `category` | Additional trade details |

---

## 📊 Key Findings

### **Export Trends**
- Global exports grew from **~785 billion USD in 1988** to **~24.7 trillion USD in 2022**.  
- Despite short-term drops, the long-term trajectory shows **steady expansion** in global trade.

### **Import Trends**
- Imports rose from **671 billion USD in 1988** to **26.7 trillion USD in 2022**, mirroring export growth.  
- The overall upward trend demonstrates increased globalization and trade dependency.

---

### 🌐 **Top Importing Economies (1988–2022)**
| Rank | Country / Region | Total Imports (USD) |
|------|------------------|---------------------|
| 1️⃣ | United States | 54.83 Trillion |
| 2️⃣ | European Union (EU-28) | 43.94 Trillion |
| 3️⃣ | China | 32.96 Trillion |
| 4️⃣ | Germany | 27.35 Trillion |
| 5️⃣ | Japan | 17.93 Trillion |

---

### 🚢 **Top Exporting Economies (1988–2022)**
| Rank | Country / Region | Total Exports (USD) |
|------|------------------|---------------------|
| 1️⃣ | European Union (EU-28) | 41.70 Trillion |
| 2️⃣ | China | 39.86 Trillion |
| 3️⃣ | United States | 34.87 Trillion |
| 4️⃣ | Germany | 32.65 Trillion |
| 5️⃣ | Japan | 19.33 Trillion |

These results highlight the **dominance of major economies** such as the **USA, EU, China, Germany, and Japan** in shaping global trade.

---

### 🏭 **Commodity Category Insights**
- **Top Exported Goods:**  
  Unspecified commodities, **petroleum oils**, **medicaments**, and **aircraft parts**.  
- **Top Imported Goods:**  
  **Crude petroleum oils**, unspecified commodities, and **medicaments**.  

These categories underline the global reliance on **energy, pharmaceuticals, and manufacturing sectors**.

---

### 📉 **2009 Financial Crisis Impact**
- 2009 marked the **largest drop in international trade** since 2000.  
- Exports and imports across all major economies fell sharply.  
- Most affected commodity groups included:  
  - Vegetable materials, textiles, cork, tin, explosives, and resins.  
  - Reflecting **reduced global consumption and disrupted supply chains**.

---

## 🧠 Interpretation
This large-scale analysis reveals:
- Consistent **growth and resilience** in global trade.  
- The **2009 crisis** as a defining global economic event.  
- Strong dominance of **energy, industry, and healthcare** in trade composition.  
- Central roles of the **United States, EU, China, Germany, and Japan** in both imports and exports.

---

## ⚙️ Technologies Used
- **Python 3.10+**
- **Pandas** – Data manipulation  
- **Matplotlib / Seaborn** – Visualization  
- **Jupyter Notebook** – Analysis environment  

---

## 🧩 File Structure
