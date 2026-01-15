# BMW Used Car Market Analysis

A comprehensive exploratory data analysis (EDA) project analyzing the BMW used car market dataset. This project provides detailed insights into pricing patterns, fuel efficiency, and performance trends in the used BMW car market.

## 📊 Dataset Information

- **Total Records:** 10,781
- **Total Features:** 9
- **Dataset Source:** [Kaggle - BMW Dataset](https://www.kaggle.com/datasets/algozee/bmw-dataset)

### Features

- `model`: BMW vehicle model
- `year`: Year of manufacture
- `price`: Listed price of the vehicle (£)
- `transmission`: Type of transmission (Automatic, Manual, Semi-Auto)
- `mileage`: Distance driven (miles)
- `fuelType`: Type of fuel used (Petrol, Diesel, Hybrid, Electric, Other)
- `tax`: Road tax amount (£)
- `mpg`: Fuel efficiency (miles per gallon)
- `engineSize`: Engine size in liters

## 🎯 Project Overview

This project provides a thorough exploratory data analysis of the BMW used car market, including:

1. **Data Quality Assessment** - Missing values, duplicates, and consistency checks
2. **Statistical Summary** - Comprehensive descriptive statistics
3. **Univariate Analysis** - Distribution analysis of all features
4. **Bivariate Analysis** - Relationship analysis between variables
5. **Multivariate Analysis** - Advanced pattern recognition and heatmaps
6. **Advanced Insights** - Price per mile, car age analysis, and fuel efficiency patterns

## 📁 Project Structure

```
BMW Used Car Market Analysis Dataset/
├── README.md
├── bmw.csv                          # Dataset file
├── notebook/
│   └── 01_Exploratory_Data_Analysis.ipynb  # Main EDA notebook
└── AboutDataset.rtfd/               # Dataset documentation
```

## 🚀 Getting Started

### Prerequisites

- Python 3.7+
- Jupyter Notebook or JupyterLab
- Required Python packages:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scipy

### Installation

1. Clone this repository:
```bash
git clone https://github.com/YOUR_USERNAME/bmw-used-car-analysis.git
cd bmw-used-car-analysis
```

2. Install required packages:
```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open `notebook/01_Exploratory_Data_Analysis.ipynb`

### Running on Kaggle

The notebook automatically detects if it's running on Kaggle and uses the appropriate dataset path:
- **Kaggle Path:** `/kaggle/input/bmw-dataset/bmw.csv`
- **Local Path:** `../bmw.csv`

Simply upload the notebook to Kaggle and add the dataset: [BMW Dataset](https://www.kaggle.com/datasets/algozee/bmw-dataset)

## 📈 Key Findings

- **Price Analysis:** Mean price £22,733, with strong correlation to year (0.624) and negative correlation to mileage (-0.605)
- **Model Distribution:** 24 unique BMW models, with 3 Series being the most common (22.66%)
- **Fuel Efficiency:** Average MPG varies significantly by fuel type, with electric vehicles showing exceptional efficiency
- **Transmission Types:** Semi-Auto (43.28%), Automatic (33.28%), Manual (23.44%)
- **Market Trends:** Clear depreciation patterns based on car age and mileage

## 📊 Visualizations

The notebook includes 20+ comprehensive visualizations:
- Distribution plots (histograms, box plots, Q-Q plots)
- Correlation heatmaps
- Scatter plots with trend lines
- Multivariate heatmaps
- Pair plots
- Advanced pattern analysis

## 🔍 Analysis Sections

1. **Data Loading & Initial Inspection**
2. **Data Quality Assessment**
3. **Statistical Summary**
4. **Univariate Analysis - Distributions**
5. **Bivariate Analysis - Relationships**
6. **Multivariate Analysis**
7. **Advanced Insights and Patterns**
8. **Summary Statistics and Key Findings**

## 📝 Credits

### Dataset Owner

**Dataset:** [BMW Used Car Market Analysis Dataset](https://www.kaggle.com/datasets/algozee/bmw-dataset)  
**Author:** [MUHAMMAD SHAHZAD](https://www.kaggle.com/algozee)  
**Platform:** Kaggle  
**License:** Please refer to the original dataset page for license information

This dataset provides detailed specifications and pricing data for data science projects, focusing on used BMW cars with structured data suitable for exploratory data analysis, visualization, and predictive modeling.

### Project Author

This EDA project was created as a comprehensive analysis of the BMW used car market dataset.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/YOUR_USERNAME/bmw-used-car-analysis/issues).

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

The dataset used in this project is owned by MUHAMMAD SHAHZAD and is available on Kaggle. Please refer to the original dataset page for dataset-specific licensing information.

## 🙏 Acknowledgments

- **MUHAMMAD SHAHZAD** for providing the comprehensive BMW used car market dataset on Kaggle
- Kaggle community for hosting the dataset and providing a platform for data science projects

## 📧 Contact

For questions or suggestions about this analysis, please open an issue in the repository.

---

**Note:** This project is for educational and research purposes. Always refer to the original dataset source for the most up-to-date information and licensing terms.
