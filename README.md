# 🧼 Dr. Semmelweis Handwashing Discovery
## The Tragic Discovery of Handwashing: Statistical Analysis & Historical Data Science

> *"The statistics do not lie. They prove conclusively that the introduction of handwashing... has reduced the mortality rate."* - Dr. Ignaz Semmelweis, 1861

This project recreates one of the most important medical discoveries in history through data science. Using authentic historical data from Vienna General Hospital (1841-1849), we follow Dr. Ignaz Semmelweis's groundbreaking statistical analysis that proved handwashing saves lives.

## 📊 Project Overview

### Historical Context
In the 1840s, **childbed fever** (puerperal sepsis) was killing 10-35% of women giving birth in European hospitals. The medical establishment believed illness was caused by "bad air" (miasma theory) or supernatural forces. Dr. Semmelweis, a Hungarian physician at Vienna General Hospital, used data-driven analysis to challenge these beliefs and discover the true cause.

### The Mystery
Vienna General Hospital had two maternity clinics:
- **Clinic 1**: Run by doctors and medical students who performed autopsies
- **Clinic 2**: Run by midwives who did not perform autopsies

Women begged not to be admitted to Clinic 1, and the mortality rates told a shocking story.

### The Discovery
Through meticulous data collection and statistical analysis, Semmelweis discovered that doctors were unknowingly carrying "cadaverous particles" from autopsy rooms to delivery wards. His solution: mandatory handwashing with chlorinated lime solutions.

## 🔬 Data Analysis Highlights

### Statistical Methods Used
- **Descriptive Statistics**: Mortality rate calculations and comparisons
- **Time Series Analysis**: Monthly trends and intervention impact
- **Hypothesis Testing**: t-tests to prove statistical significance
- **Data Visualization**: Multiple chart types to reveal patterns

### Key Findings
| Metric | Value | Context |
|--------|-------|---------|
| **Overall Mortality (1840s Vienna)** | 7.08% | 393x higher than modern rates (0.018%) |
| **Clinic 1 Average Death Rate** | ~10% | Doctor-run clinic |
| **Clinic 2 Average Death Rate** | ~4% | Midwife-run clinic |
| **Post-Handwashing Reduction** | ~90% | Dramatic improvement after May 1847 |

## 📁 Project Structure

```
├── Dr_Semmelweis_Handwashing_Discovery.ipynb  # Main analysis notebook
├── annual_deaths_by_clinic.csv                # Yearly comparison data (1841-1846)
├── monthly_deaths.csv                          # Monthly timeline data (1841-1849)
└── README.md                                   # This file
```

### Data Files Description

**`annual_deaths_by_clinic.csv`** (12 rows)
- Comparative annual data between two clinics
- Columns: year, births, deaths, clinic
- Reveals the stark difference in mortality rates

**`monthly_deaths.csv`** (98 rows)  
- Monthly granular data showing intervention impact
- Columns: date, births, deaths
- Shows dramatic reduction after handwashing implementation (May 1847)

## 🛠️ Technologies & Libraries

### Core Technologies
- **Python 3.7+** - Primary programming language
- **Jupyter Notebook** - Interactive analysis environment

### Data Science Stack
- **pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **SciPy** - Statistical analysis and hypothesis testing

### Visualization Libraries
- **Matplotlib** - Static plotting and twin-axis charts
- **Seaborn** - Statistical data visualization
- **Plotly** - Interactive charts and dashboards

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn plotly scipy jupyter
```

### Running the Analysis
1. Clone this repository
2. Install required dependencies
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook Dr_Semmelweis_Handwashing_Discovery.ipynb
   ```
4. Run all cells to reproduce the analysis

## 📈 Key Visualizations

The notebook includes several compelling visualizations:

1. **Twin-Axis Time Series**: Monthly births vs deaths over time
2. **Comparative Bar Charts**: Annual mortality rates by clinic
3. **Statistical Distributions**: Death rate distributions and hypothesis testing
4. **Before/After Analysis**: Impact of handwashing intervention

## 🎯 Learning Outcomes

This project demonstrates:

### Data Science Skills
- **Data Cleaning**: Handling historical datasets
- **Exploratory Data Analysis**: Uncovering patterns in medical data
- **Statistical Testing**: Proving hypotheses with t-tests
- **Data Visualization**: Creating compelling charts for scientific communication

### Historical Significance
- **Scientific Method**: How data-driven analysis challenges established beliefs
- **Medical History**: Understanding the evolution of hygiene practices
- **Statistical Thinking**: The power of evidence-based decision making

## 🏆 Historical Impact

Dr. Semmelweis's discovery was initially rejected by the medical establishment, leading to his dismissal and mental breakdown. However, his work laid the foundation for:

- **Germ Theory of Disease** (later proven by Pasteur and Lister)
- **Modern Surgical Hygiene** practices
- **Evidence-Based Medicine** methodology
- **Hospital Infection Control** protocols

Today, hand hygiene prevents millions of deaths annually and remains one of the most important medical practices worldwide.

## 📚 Additional Resources

- [Original German Text](http://www.deutschestextarchiv.de/book/show/semmelweis_kindbettfieber_1861) - Semmelweis's 1861 publication
- [English Translation](http://graphics8.nytimes.com/images/blogs/freakonomics/pdf/the%20etiology,%20concept%20and%20prophylaxis%20of%20childbed%20fever.pdf) - "The Etiology, Concept and Prophylaxis of Childbed Fever"
- [WHO Hand Hygiene Guidelines](https://www.who.int/gpsc/5may/Guide_to_Implementation.pdf) - Modern hand hygiene practices

## 🤝 Contributing

This project is educational in nature. Feel free to:
- Suggest additional analyses
- Improve visualizations
- Add historical context
- Enhance documentation

## 📄 License

This project is open source and available under the MIT License.

---

*"Semmelweis's work represents one of the earliest examples of evidence-based medicine and the power of statistical analysis to save lives."*
