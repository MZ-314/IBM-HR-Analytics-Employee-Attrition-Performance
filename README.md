# IBM HR Analytics: Employee Attrition & Performance

A comprehensive data analysis project examining employee attrition patterns using the IBM HR Analytics dataset to identify key factors driving turnover and provide actionable retention strategies.

## 📊 Project Overview

This project analyzes 1,470 employee records across 35 attributes to understand what drives employee attrition in organizations. Through exploratory data analysis and visualization, the study reveals critical insights about turnover patterns and provides data-driven recommendations for improving employee retention.

### Key Findings

- **Overall Attrition Rate**: 16.12% (237 out of 1,470 employees)
- **Highest Risk Factors**:
  - Overtime work: 30.53% attrition rate (3x baseline)
  - Young employees (18-25): 34.78% attrition rate
  - No stock options: 24.41% attrition rate
  - Low job satisfaction: 22.84% attrition rate
  - Sales Representatives: ~40% attrition rate

- **Income Gap**: $2,045 average difference between employees who left vs. stayed
- **Age Factor**: Departing employees averaged 33.6 years vs. 37.6 years for retained employees

## 🎯 Objectives

1. Understand current turnover rates across demographics and departments
2. Identify key factors influencing employee attrition
3. Analyze relationships between satisfaction, compensation, and retention
4. Provide actionable recommendations to reduce turnover

## 📁 Project Structure

```
├── Charts/                      # All visualization outputs
│   ├── attrition_distribution.png
│   ├── dashboard.png
│   ├── correlation_heatmap.png
│   └── ... (20+ charts)
├── codes/
│   └── IBM_HR_Analytics.ipynb  # Main analysis notebook
├── data/
│   ├── ibmhr.csv               # Raw dataset
│   └── attrition_summary.csv   # Analysis summary
└── docs/
    └── ibm_hr_analytics_report.pdf  # Comprehensive report
```

## 🔧 Technologies Used

- **Python 3.x**
- **Data Analysis**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Environment**: Google Colab, Jupyter Notebook

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/ibm-hr-analytics.git
cd ibm-hr-analytics
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook codes/IBM_HR_Analytics.ipynb
```

## 🚀 Usage

### Running the Analysis

1. Open `codes/IBM_HR_Analytics.ipynb` in Jupyter Notebook or Google Colab
2. Ensure the dataset path points to `data/ibmhr.csv`
3. Run all cells sequentially to reproduce the analysis
4. Generated charts will be saved to the `Charts/` directory

### Key Analysis Sections

1. **Data Loading & Preprocessing**: Load data, check quality, handle missing values
2. **Demographic Analysis**: Age, gender, department distributions
3. **Attrition Analysis**: Calculate rates across various factors
4. **Satisfaction Analysis**: Job satisfaction, work-life balance, environment
5. **Compensation Analysis**: Income, salary hikes, stock options
6. **Visualization Dashboard**: Comprehensive overview of all findings

## 📈 Key Insights

### Demographic Patterns
- Younger employees (18-25 years) show 34.78% attrition, the highest among all age groups
- Single employees have higher turnover than married employees
- Gender shows minimal impact on attrition rates

### Work Conditions
- Overtime increases attrition by nearly 3x (30.53% vs 10.44%)
- Frequent business travelers show elevated attrition
- Longer commutes correlate with higher turnover

### Compensation & Benefits
- $2,045 average income gap between leavers and stayers
- Employees without stock options show 24.41% attrition
- Entry-level positions (Job Level 1) face highest turnover

### Job Satisfaction
- Low job satisfaction (Level 1): 22.84% attrition
- Very high satisfaction (Level 4): 11.33% attrition
- Poor work-life balance strongly correlates with departures

### Role-Specific Patterns
- Sales Representatives: ~40% attrition (highest)
- Laboratory Technicians: ~24% attrition
- Managers & Research Directors: <5% attrition (lowest)

## 💡 Recommendations

Based on the analysis, eight data-driven recommendations were developed:

1. **Optimize Overtime**: Implement workload caps and flexible scheduling
2. **Competitive Compensation**: Regular market-aligned salary reviews
3. **Expand Stock Options**: Extend equity incentives to broader employee base
4. **Career Development**: Clear promotion pathways and skill development programs
5. **Enhance Engagement**: Recognition programs and feedback mechanisms
6. **Target Young Employees**: Mentorship and early leadership exposure
7. **Role-Specific Support**: Enhanced support for high-risk positions like Sales
8. **Flexible Work**: Hybrid models to reduce commute and travel burden

## 📊 Visualizations

The project includes 20+ comprehensive visualizations:

- Overall attrition distribution
- Demographic breakdowns (age, gender, department)
- Satisfaction metrics across multiple dimensions
- Income and compensation analysis
- Comprehensive dashboard with 9-panel overview
- Correlation heatmap of numerical features
- Factor comparison charts

## 🎓 Dataset Information

- **Source**: IBM HR Analytics Employee Attrition dataset
- **Records**: 1,470 employees
- **Features**: 35 attributes
- **Type**: Fictional dataset created by IBM data scientists
- **Purpose**: Simulates real-world HR scenarios for analysis

### Key Features Analyzed

- **Demographics**: Age, Gender, Marital Status, Education
- **Job Information**: Department, Role, Level, Tenure
- **Satisfaction Metrics**: Job Satisfaction, Environment, Work-Life Balance
- **Compensation**: Monthly Income, Salary Hike, Stock Options
- **Work Conditions**: Overtime, Business Travel, Distance from Home
- **Career Factors**: Promotions, Training, Performance Rating

## 📝 Analysis Methodology

1. **Data Quality Assessment**: Checked for duplicates, missing values, data types
2. **Feature Engineering**: Created age groups and income brackets
3. **Exploratory Data Analysis**: Statistical summaries and distributions
4. **Comparative Analysis**: Attrition vs. non-attrition groups across all dimensions
5. **Visualization**: Multi-dimensional charts and comprehensive dashboard
6. **Insights Synthesis**: Identified patterns and extracted actionable insights

## 🔍 Future Enhancements

- Machine learning models for attrition prediction
- Employee segmentation using clustering algorithms
- Time-series analysis for attrition trends
- Interactive dashboard using Plotly or Streamlit
- A/B testing framework for retention interventions
- Cost-benefit analysis of recommended strategies

## 👥 Author

**Mustafiz Ahmed**  
UMID: 05072548678  
Unified Mentor Private Limited  
Project Period: July 2025 - January 2026

## 📄 License

This project is part of an internship program with Unified Mentor Private Limited. The IBM HR Analytics dataset is a publicly available fictional dataset created by IBM for educational purposes.

## 🤝 Acknowledgments

- IBM for creating the HR Analytics dataset
- Unified Mentor Private Limited for project guidance
- Python data science community for excellent tools and libraries

## 📧 Contact

For questions or collaborations, please reach out through:
- Project Repository: https://github.com/MZ-314/IBM-HR-Analytics-Employee-Attrition-Performance
- LinkedIn: https://www.linkedin.com/in/mustafizahmed314
- Email: mustafizahmed314@outlook.com

---

**Note**: This is an educational project using fictional data. All findings and recommendations should be validated with real organizational data before implementation.