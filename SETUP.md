# 🚀 Quick Setup Guide

## Prerequisites
- Python 3.7 or higher
- Git installed on your system

## Installation Steps

### 1. Clone the Repository
```bash
git clone https://github.com/Ankit-06679/excel_scrape.git
cd excel_scrape
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Scrapers

#### Global Pharmaceutical Companies (11 Companies)
```bash
# All companies with currency conversion to USD
python global_pharma_financial_scraper.py

# Top 5 companies only
python global_pharma_financial_scraper.py --companies 5

# Income statements only
python global_pharma_financial_scraper.py --statement income
```

#### Indian Pharmaceutical Companies (5 Companies)
```bash
# All Indian companies in INR
python indian_pharma_financial_scraper.py

# Top 3 companies only
python indian_pharma_financial_scraper.py --companies 3

# Balance sheets only
python indian_pharma_financial_scraper.py --statement balance
```

## 📊 Expected Output

### Global Companies
- **File**: `Global_Pharma_Financial_Statements_[timestamp].xlsx`
- **Size**: ~60KB
- **Sheets**: 45 sheets (Summary + 4 sheets per company)
- **Currency**: All converted to USD

### Indian Companies
- **File**: `Indian_Pharma_Financial_Statements_[timestamp].xlsx`
- **Size**: ~30KB
- **Sheets**: 21 sheets (Summary + 4 sheets per company)
- **Currency**: INR (Crores)

## 🔧 Troubleshooting

### Common Issues

1. **ModuleNotFoundError**: Install missing packages
   ```bash
   pip install pandas openpyxl xlsxwriter requests
   ```

2. **Permission Error**: Make sure you have write permissions in the directory

3. **Excel File Won't Open**: Ensure you have Excel or compatible software installed

### Getting Help
```bash
# View available options
python global_pharma_financial_scraper.py --help
python indian_pharma_financial_scraper.py --help
```

## 🎯 Next Steps

1. Open the generated Excel files
2. Analyze the financial data
3. Compare companies across different metrics
4. Use the data for investment analysis or research

## 📞 Support

If you encounter any issues:
1. Check this setup guide
2. Review the main README.md
3. Open an issue on GitHub
4. Contact the repository maintainer

Happy analyzing! 📈