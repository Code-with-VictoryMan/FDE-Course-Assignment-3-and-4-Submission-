# Assignment 3: Web Scraping and Data Analysis (All 8 Tasks)

This repository contains the completed Jupyter Notebook (`250200330_SaiSravan_Sec-2_lab_exam_ass3.ipynb`), scraped CSV datasets, and `matplotlib` 4-panel dashboards for all eight web scraping and data analysis tasks.

## Tasks Included
1. **Task 1**: Used Cars in Chennai (`cardekho.com`) → `task1_cardekho_cars.csv`, `task1_dashboard.png`
2. **Task 2**: Men's Watches Under ₹20,000 (`justwatches.com`) → `task2_justwatches.csv`, `task2_dashboard.png`
3. **Task 3**: Best Smart TVs Under ₹30,000 (`flipkart.com`) → `task3_flipkart_tvs.csv`, `task3_dashboard.png`
4. **Task 4**: Hotels in Chennai (`oyorooms.com`) → `task4_oyo_hotels.csv`, `task4_dashboard.png`
5. **Task 5**: Available Bikes for Rent (`bikehirechennai.com`) → `task5_bikehire_chennai.csv`, `task5_dashboard.png`
6. **Task 6**: 5G Mobiles Under ₹30,000 (`flipkart.com`) → `task6_flipkart_5g_mobiles.csv`, `task6_dashboard.png`
7. **Task 7**: Used Furniture Listings (`secondhandbazaar.in`) → `task7_secondhand_furniture.csv`, `task7_dashboard.png`
8. **Task 8**: Best-Selling Books (`flipkart.com`) → `task8_flipkart_books.csv`, `task8_dashboard.png`

---

# Assignment 4: Loading Data into Supabase (All 8 Tasks)

This repository also includes the completed Jupyter Notebook (`250200330_SaiSravan_Sec-2_lab_exam_ass4.ipynb`) for loading all eight scraped CSV datasets into **Supabase (PostgreSQL)** via Python (`psycopg2`).

- **Supabase Project URL:** `https://rgxyfgsldzcypvrzhgys.supabase.co`

## Steps Performed
1. Connected to the Supabase PostgreSQL server using `SUPABASE_DB_URL` from `.env` (excluded from Git via `.gitignore`).
2. Created all 8 tables in Supabase programmatically via Python DDL (`CREATE TABLE IF NOT EXISTS ...`).
3. Inserted all 228 records across the 8 CSV files into their respective Supabase tables.
4. Verified row counts (`CSV_Rows` vs `Supabase_Rows`) and previewed inserted records from every table:
   - `task1_cardekho_cars` (20 rows)
   - `task2_justwatches` (16 rows)
   - `task3_flipkart_tvs` (24 rows)
   - `task4_oyo_hotels` (20 rows)
   - `task5_bikehire_chennai` (64 rows)
   - `task6_flipkart_5g_mobiles` (24 rows)
   - `task7_secondhand_furniture` (20 rows)
   - `task8_flipkart_books` (40 rows)

