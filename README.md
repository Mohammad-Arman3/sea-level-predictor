# 🌊 Sea Level Predictor

This project analyzes global average sea level change since 1880 and predicts sea level rise through the year 2050.  
It is part of the **Data Analysis with Python** certification on freeCodeCamp.

## 📊 Features
- Uses historical sea level data from the **EPA** dataset.
- Creates a scatter plot of sea level vs. year.
- Fits two regression lines:
  - **1880–2014 data** (extended to 2050).
  - **2000–2014 data** (extended to 2050).
- Saves the plot as `sea_level_plot.png`.

## 🛠️ Technologies
- Python 3
- Pandas
- Matplotlib
- SciPy

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/sea-level-predictor.git
   cd sea-level-predictor
   ```
2. Install dependencies (if needed):
   ```bash
   pip install pandas matplotlib scipy
   ```
3. Run the project:
   ```bash
   python main.py
   ```
   This will generate **`sea_level_plot.png`**.

## 📂 Files
- `sea_level_predictor.py` → Main analysis & plotting code.
- `main.py` → Runner file.
- `test_module.py` → Unit tests.
- `epa-sea-level.csv` → Dataset (from EPA).
- `sea_level_plot.png` → Generated plot.
- `.gitignore` → Ignore unnecessary files.
- `README.md` → Project documentation.

---

📌 Data Source: [EPA – Global Average Absolute Sea Level Change, 1880-2014](https://datahub.io/core/sea-level-rise)
