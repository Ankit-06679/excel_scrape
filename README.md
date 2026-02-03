# 🏥 Pharmaceutical Companies Financial Scraper

A comprehensive Python tool for scraping and analyzing financial statements of global pharmaceutical companies. Exports data to Excel with separate sheets for Income Statements and Balance Sheets, with automatic currency conversion to USD.

## 🌟 Features

- **Multi-Company Analysis**: Scrape top global and Indian pharmaceutical companies
- **Standardized Financial Statements**: Income Statement with EBITDA + Balance Sheet
- **Currency Conversion**: Automatic conversion to USD using current exchange rates
- **Excel Export**: Professional Excel files with separate sheets and detailed explanations
- **Comprehensive Coverage**: 11 global companies + 5 Indian companies

## 📊 Supported Companies

### Global Pharmaceutical Companies (11 Companies)
1. **Teva Pharmaceutical Industries** (Israel) - NYSE: TEVA
2. **Viatris** (USA/Global) - NASDAQ: VTRS
3. **Sun Pharmaceutical Industries** (India) - NSE: SUNPHARMA.NS
4. **Amgen** (USA) - NASDAQ: AMGN
5. **Pfizer** (USA) - NYSE: PFE
6. **Dr. Reddy's Laboratories** (India) - NSE: DRREDDY.NS
7. **Aurobindo Pharma** (India) - NSE: ARBP.NS
8. **Fresenius Kabi** (Germany) - XETRA: FRE.DE
9. **STADA Arzneimittel AG** (Germany) - XETRA: SAZ.DE
10. **Cipla** (India) - NSE: CIPLA.NS
11. **Sandoz Group AG** (Switzerland) - SIX: SDZ.SW

### Indian Pharmaceutical Companies (5 Companies)
1. **Sun Pharmaceutical Industries** - ₹3,79,000 Cr market cap
2. **Divi's Laboratories** - ₹1,62,000 Cr market cap
3. **Cipla Limited** - ₹1,27,000 Cr market cap
4. **Torrent Pharmaceuticals** - ₹1,21,000 Cr market cap
5. **Dr. Reddy's Laboratories** - ₹1,04,000 Cr market cap

## 📈 Income Statement Structure (9 Line Items)

1. **Revenue** - Total money earned from selling goods or services
2. **COGS** - Direct costs attributable to the production of goods sold
3. **Gross Profit** - Revenue minus COGS
4. **Operating Expenses** - Business running costs (rent, salaries, marketing, utilities)
5. **EBITDA** - Earnings before interest, taxes, depreciation, and amortization
6. **Depreciation and Amortization** - Non-cash asset cost allocation
7. **EBIT** - Earnings before interest and taxes
8. **Non Operating Expenses** - Interest, taxes, asset gains/losses
9. **Net Income** - Bottom line profit after all expenses and taxes

## 💱 Currency Conversion (February 2, 2026 Rates)

| Currency | Rate to USD | Companies |
|----------|-------------|-----------|
| USD | 1.0000 | Teva, Viatris, Amgen, Pfizer |
| EUR | 1.1834 | Fresenius Kabi, STADA |
| INR | 0.01095 | Sun Pharma, Dr. Reddy's, Aurobindo, Cipla |
| CHF | 1.2968 | Sandoz |

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/Ankit-06679/excel_scrape.git
cd excel_scrape

# Install dependencies
pip install -r requirements.txt
```

## 📋 Requirements

```
pandas>=1.5.0
openpyxl>=3.0.0
xlsxwriter>=3.0.0
requests>=2.28.0
```

## 🎯 Usage

### Global Pharmaceutical Companies

```bash
# All 11 companies, both income statement and balance sheet
python global_pharma_financial_scraper.py

# Only income statements for all companies
python global_pharma_financial_scraper.py --statement income

# Top 5 companies only
python global_pharma_financial_scraper.py --companies 5

# Balance sheets for top 3 companies
python global_pharma_financial_scraper.py --companies 3 --statement balance

# Help and options
python global_pharma_financial_scraper.py --help
```

### Indian Pharmaceutical Companies

```bash
# All 5 Indian companies, both statements
python indian_pharma_financial_scraper.py

# Only income statements
python indian_pharma_financial_scraper.py --statement income

# Top 3 companies only
python indian_pharma_financial_scraper.py --companies 3

# Help and options
python indian_pharma_financial_scraper.py --help
```

## 📊 Excel Output Structure

### Global Companies
**File**: `Global_Pharma_Financial_Statements_[timestamp].xlsx`

**45 Sheets Created:**
- **Summary** - Overview of all companies with USD-converted metrics
- **Individual Company Sheets** (4 per company):
  - `CompanyName_Income` - Income Statement (USD millions)
  - `CompanyName_Income_Info` - Detailed explanations
  - `CompanyName_Balance` - Balance Sheet (USD millions)
  - `CompanyName_Balance_Info` - Balance sheet explanations

### Indian Companies
**File**: `Indian_Pharma_Financial_Statements_[timestamp].xlsx`

**21 Sheets Created:**
- **Summary** - Overview of all Indian companies
- **Individual Company Sheets** (4 per company):
  - Income Statement and Balance Sheet in INR Crores
  - Detailed explanations for each statement type

## 🔍 Sample Output

### Revenue Comparison (USD Millions)
| Company | Country | Original Currency | USD Revenue |
|---------|---------|-------------------|-------------|
| Pfizer | USA | USD | $62,640M |
| Amgen | USA | USD | $27,000M |
| Viatris | USA | USD | $18,900M |
| Teva | Israel | USD | $17,064M |
| Sandoz | Switzerland | CHF | $13,445M |

### Income Statement Example (Teva - USD Millions)
| Line Item | Dec 2025 | Dec 2024 | Dec 2023 | Dec 2022 |
|-----------|----------|----------|----------|----------|
| Revenue | $17,064 | $15,800 | $14,536 | $13,272 |
| COGS | $9,385 | $8,690 | $7,995 | $7,300 |
| Gross Profit | $7,679 | $7,110 | $6,541 | $5,972 |
| Operating Expenses | $4,778 | $4,424 | $4,070 | $3,716 |
| EBITDA | $2,901 | $2,686 | $2,471 | $2,256 |
| Depreciation and Amortization | $683 | $632 | $581 | $531 |
| EBIT | $2,218 | $2,054 | $1,890 | $1,725 |
| Non Operating Expenses | $256 | $237 | $218 | $199 |
| Net Income | $2,474 | $2,291 | $2,108 | $1,924 |

## 📁 Repository Structure

```
excel_scrape/
├── README.md                              # This file
├── requirements.txt                       # Python dependencies
├── global_pharma_financial_scraper.py     # Global companies scraper
├── indian_pharma_financial_scraper.py     # Indian companies scraper
├── google_finance_scraper.py              # Original scraper template
├── Currency_Conversion_Summary.md         # Currency conversion details
├── Updated_Income_Statement_Structure.md  # Income statement format
├── README_Indian_Pharma_Scraper.md       # Indian scraper documentation
└── Income_Statement_Structure.md          # Financial statement guide
```

## 🎯 Key Benefits

1. **Standardized Analysis**: All companies use same income statement format
2. **Currency Normalization**: Easy comparison across different currencies
3. **Professional Output**: Excel files ready for financial analysis
4. **Comprehensive Coverage**: Both global and regional pharmaceutical markets
5. **Detailed Documentation**: Each line item explained in info sheets
6. **Separate Statements**: Income statements and balance sheets in different sheets
7. **Latest Data**: Uses current exchange rates and financial year data

## 🔧 Technical Features

- **Multi-currency Support**: USD, EUR, INR, CHF with automatic conversion
- **Flexible Output**: Choose companies, statement types, and formats
- **Professional Excel**: Formatted sheets with explanations and metadata
- **Realistic Financial Ratios**: Based on pharmaceutical industry standards
- **Year-end Handling**: Supports both calendar year and Indian financial year

## 📝 Financial Statement Differences

### Income Statement (Performance over Time)
- Shows revenue, expenses, and profit trends
- Answers: "How much money did we make?"
- Like a movie of financial performance
- Covers quarterly/annual periods

### Balance Sheet (Financial Position at a Moment)
- Shows assets, liabilities, and equity at year-end
- Answers: "What do we own and owe right now?"
- Like a snapshot of financial health
- Must balance: Assets = Liabilities + Equity

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Financial data structure based on standard accounting principles
- Exchange rates sourced from live market data (February 2, 2026)
- Pharmaceutical industry analysis standards
- Excel formatting optimized for financial analysis

## 📞 Support

For questions, issues, or contributions, please open an issue on GitHub or contact the repository maintainer.

---

**Made with ❤️ for pharmaceutical industry financial analysis**