🍽️ Restaurant Tipping Analysis Using Python

📌 Project Overview

Restaurant Tipping Analysis is a Python-based Data Analysis Project that explores restaurant tipping patterns using the Seaborn Tips Dataset.

The project analyses how tips vary according to different factors such as total bill, day, meal time, smoker status, and party size. It uses Python libraries to clean, process, analyse, and visualize data through charts and statistical summaries.

🎯 Project Objectives

- Analyse restaurant tipping patterns using Python.
- Calculate the tip percentage for each transaction.
- Compare average tips across different days.
- Analyse Lunch vs Dinner tipping patterns.
- Compare tipping behaviour between smokers and non-smokers.
- Study the relationship between party size and tip amount.
- Understand the correlation between total bill, tip, and party size.
- Generate charts and export analysis results into CSV files.

🛠️ Technologies Used

- Python – Programming language.
- Pandas – Data manipulation and analysis.
- NumPy – Numerical computing library.
- Matplotlib – Data visualization.
- Seaborn – Statistical visualization and dataset loading.
- CSV – Storing and exporting data.

📊 Dataset Information

The project uses the publicly available Seaborn Tips Dataset.

- Total Records: 244
- Original Columns: 7

Dataset Columns:

- total_bill
- tip
- sex
- smoker
- day
- time
- size

🔍 Analysis Performed

1. Day-wise Tip Analysis: Compares average tips across Thursday, Friday, Saturday, and Sunday.
2. Lunch vs Dinner Analysis: Identifies which meal time has a higher average tip.
3. Smoker vs Non-Smoker Analysis: Compares average tips based on smoker status.
4. Party Size Analysis: Studies how average tips vary with the number of customers.
5. Correlation Analysis: Examines relationships between total bill, tip, and party size using a heatmap.




📁 Project Structure

Restaurant-Tipping-Analysis/
│
├── main.py
├── tips_data.csv
├── analysis_results.csv
├── report.txt
├── requirment.txt
├── readme.md
│
└── charts/
    ├── day_wise_tips.png
    ├── lunch_vs_dinner.png
    ├── smoker_vs_non_smoker.png
    ├── party_size_vs_tip.png
    └── correlation_heatmap.png

⚙️ How to Run the Project

Step 1: Clone the repository

git clone https://github.com/ashwinisingh2400/RESTAURANT-TIPPING-ANALYSIS.git

Step 2: Open the project folder

cd RESTAURANT-TIPPING-ANALYSIS

Step 3: Install the required libraries

python -m pip install -r requirment.txt

Step 4: Run the Python program

python main.py

Note: Internet access may be required initially to load the Seaborn dataset. Ensure the "charts" folder exists before running the program.

📂 Project Outputs

The program generates:

- "tips_data.csv" – Original dataset saved locally.
- "analysis_results.csv" – Summary of important findings.
- "charts/" – Five generated visualizations.
- Console output – Dataset information, statistical summaries, group comparisons, and correlation results.

🚀 Future Scope

- Expand the analysis using larger restaurant datasets.
- Compare tip percentages across different categories.
- Add more data validation checks.
- Display sample sizes alongside charts.
- Develop an interactive dashboard for exploring results.

👩‍💻 Project Team

K.R. Mangalam University
B.Tech – Computer Science and Engineering
Semester 1 | Section C

- Ashwini Kumar Singh
- Harshit S
- Kanishka Gupta
- Sakshi
- Khushi Lakhani

Project Supervisor: Dr. Ravinder Beniwal

---

⭐ This project demonstrates the practical application of Python, data analysis, statistical calculations, and data visualization.
