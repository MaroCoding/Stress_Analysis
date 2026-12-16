# Student Stress & Academic Habits — Statistical Analysis

An exploratory and statistical analysis examining how **stress levels, sleep duration, study hours, phone usage, and physical activity** relate among university students.

## Hypothesis
> University students who sleep less and study more hours per day report higher stress levels, while regular physical activity acts as a moderating factor that reduces overall stress.

## Repository Contents
| File | Description |
| :--- | :--- |
| `stress_analysis.ipynb` | Full EDA, visualizations, and statistical hypothesis tests |
| `Stress_dataset.csv` | Survey dataset of university students' academic and lifestyle habits |

## Dataset Features
* **Major** — Student's academic major
* **Stress Level** — Self-reported average stress rating (1–10)
* **Sleep Hours** — Average nightly sleep duration
* **Study Hours** — Average daily study hours
* **Phone Usage** — Average daily screen/phone hours
* **Academic Overwhelm** — Frequency of feeling overwhelmed by workload
* **Physical Activity** — Weekly exercise participation and frequency (days/week)

## Tech Stack
* **Python 3**
* **Pandas & NumPy** — Data cleaning and aggregation
* **Matplotlib & Seaborn** — Statistical visualizations
* **SciPy** — Hypothesis testing and correlation analysis

## How to Run
```bash
git clone https://github.com/MaroCoding/Stress_Analysis.git
cd Stress_Analysis
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook stress_analysis.ipynb
```
