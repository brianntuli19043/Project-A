# **Springer Capital — Referral Program ETL & Data Profiling Pipeline** 

## **Overview** 

This project implements a modular data profiling and ETL pipeline using **Python** and **Pandas** to model Springer Capital's user referral program, convert UTC timestamps to local club/transaction timezones, flag potential fraud, and evaluate reward eligibility across all 46 referral records. 

### **Key Deliverables** 

- src/profile_data.py — Profiles all 7 source CSV datasets (row counts, null counts, populated percentages, distinct counts, and min/max values) and exports output/data_profiling_summary.csv. 

- src/transform.py — Cleans, deduplicates, joins, and transforms the 7 source tables into a validated 46-row report exported to output/referral_report.csv and output/referral_report.xlsx. 

- Dockerfile & requirements.txt — Containerizes the pipeline for reproducible execution with external volume mounts. 

- README.md — Setup, operational instructions, and business-logic documentation. 

## **Project Structure** 

springer-referral-pipeline/ ├── data/                         # Input CSV datasets (7 source tables) │   ├── lead_logs.csv │   ├── paid_transactions.csv │   ├── referral_rewards.csv │   ├── user_logs.csv │   ├── user_referral_logs.csv │   ├── user_referral_statuses.csv │   └── user_referrals.csv ├── output/                       # Generated reports & profiling summaries │   ├── data_profiling_summary.csv │   ├── referral_report.csv │   └── referral_report.xlsx ├── src/ │   ├── profile_data.py           # Source table profiling script │   └── transform.py              # Core referral ETL & fraud-detection pipeline ├── Dockerfile                    # Container definition ├── requirements.txt              # Python dependencies └── README.md                     # Project documentation 

## **Local Setup & Execution (Windows / macOS / Linux)** 

### **1. Prerequisites** 

- **Python 3.10+** installed and available on your PATH. 

- All 7 source .csv files placed inside the data/ directory. 

### **2. Create & Activate a Virtual Environment** 

# Windows (Command Prompt) python -m venv .venv .venv\Scripts\activate 

# macOS / Linux python3 -m venv .venv source .venv/bin/activate 

### **3. Install Dependencies** 

pip install -r requirements.txt 

### **4. Run Data Profiling** 

python src/profile_data.py 

This generates output/data_profiling_summary.csv summarizing schema types, null counts, populated rates, distinct values, and value ranges for every column across all 7 tables. 

### **5. Run the Referral Transformation Pipeline** 

python src/transform.py 

This executes the full ETL pipeline, asserts the 46-row output grain, and writes: 

- output/referral_report.csv 

- output/referral_report.xlsx 

## **Docker Containerization & Execution** 

**Note:** Ensure **Docker Desktop** (or Docker Engine) is installed and running before executing Docker commands. 

### **1. Build the Docker Image** 

From the project root directory (springer-referral-pipeline/): docker build -t springer-referral-pipeline . 

### **2. Run the Container (Mounting External data/ and output/ Folders)** 

To keep input data and generated reports outside the container: 

#### **Windows (Command Prompt):** 

docker run --rm -v "%cd%\data:/app/data" -v "%cd%\output:/app/output" springer-referral-pipeline 

#### **Windows (PowerShell):** 

docker run --rm -v "${PWD}\data:/app/data" -v "${PWD}\output:/app/output" springer-referral-pipeline 

**macOS / Linux:** docker run --rm -v " (𝑝𝑤𝑑)/𝑑𝑎𝑡𝑎: /𝑎𝑝𝑝/𝑑𝑎𝑡𝑎" −𝑣" (pwd)/output:/app/output" springer-referral-pipeline 

### **3. Run Data Profiling Inside Docker (Optional)** 

docker run --rm -v "%cd%\data:/app/data" -v "%cd%\output:/app/output" springer-referral-pipeline python src/profile_data.py 

## **Business Logic & Transformation Rules** 

### **1. Deduplication & Join Integrity** 

- **Base Grain:** user_referrals.csv (46 rows). 

- **Users (user_logs.csv):** Deduplicated per user_id keeping the latest record (sort_values(["user_id", "is_deleted", "id"])), joined separately as referrer_* and referee_*. 

- ● **Referral Logs (user_referral_logs.csv):** Aggregated per user_referral_id to capture log counts, reward grant flags (any_reward_granted), and earliest/latest timestamps without row fan-out. 

- **Transactions (paid_transactions.csv):** Deduplicated on transaction_id. 

- **Leads (lead_logs.csv):** Deduplicated per lead_id and joined **only** when referral_source == "Lead". 

### **2. Timezone Conversion** 

- All source timestamps are parsed as **UTC** and converted to local timestamps (referral_at_local, transaction_at_local) using timezone_transaction, falling back to timezone_homeclub and defaulting to Asia/Jakarta (UTC+7) or Asia/Makassar (UTC+8). 

### **3. Source Category & String Standardization** 

- referral_source_category: 

   - User Sign Up \rightarrow Online 

   - Draft Transaction \rightarrow Offline 

   - Lead \rightarrow lead_logs.source_category 

- Text fields are standardized with Title/Initcap casing, while club and location identifiers (referrer_homeclub, referee_homeclub, transaction_location) remain uppercase. 

### **4. Fraud Detection & Reward Business Logic (is_business_logic_valid)** 

- **Fraud Flag (is_fraud_flag):** Flags self-referrals (referrer_id == referee_id), matching referrer/referee phone numbers, or deleted referrer accounts (referrer_is_deleted == True). 

- **Valid Referral Reward (is_business_logic_valid == True):** 

   1. **Successful Rewarded Referral:** num_reward_days > 0, referral_status == "Berhasil", valid transaction_id with transaction_status == "PAID" and transaction_type == "NEW", transaction occurred **after** referral_at within the **same calendar month** , referrer membership is active/unexpired, referrer account is not deleted, and reward is granted (any_reward_granted == True). 

   2. **Pending / Unsuccessful Unrewarded Referral:** referral_status is "Menunggu" or "Tidak Berhasil" and no reward value is assigned (num_reward_days == 0). 

- **Invalid Referral Reward (is_business_logic_valid == False):** 

   - Positive reward assigned when status is not "Berhasil" or when transaction_id is missing. 

   - Status is "Berhasil" with missing/zero reward value. 

   - No reward assigned despite a "PAID" transaction occurring after referral creation. 

   - Transaction occurred before referral_at. 

## **Security & Credentials Policy** 

- No API keys, database passwords, or cloud credentials are hardcoded in this repository. All input/output paths resolve dynamically relative to the project root or mounted Docker volumes. 

