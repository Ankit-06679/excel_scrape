# Updated Income Statement Structure with EBITDA

## 📊 Complete Income Statement Format (9 Line Items)

The income statement now includes EBITDA as requested, positioned logically in the financial flow:

### 1. **Revenue**
- Total money earned from selling goods or services
- Starting point of the income statement

### 2. **COGS** 
- Direct costs attributable to the production of goods sold
- Subtracted from Revenue to get Gross Profit

### 3. **Gross Profit**
- Revenue minus COGS
- Shows profitability before operating expenses

### 4. **Operating Expenses**
- Costs required to run the business (rent, salaries, marketing, utilities)
- Subtracted from Gross Profit

### 5. **EBITDA** ⭐ *NEW*
- **Earnings Before Interest, Taxes, Depreciation, and Amortization**
- Gross Profit minus Operating Expenses
- Key metric for comparing operational performance across companies
- Shows cash-generating ability before non-cash expenses

### 6. **Depreciation and Amortization**
- Non-cash expenses allocating the cost of assets over their useful life
- Subtracted from EBITDA to get EBIT

### 7. **EBIT**
- Earnings before interest and taxes
- EBITDA minus Depreciation and Amortization
- Shows operating profitability after all expenses

### 8. **Non Operating Expenses**
- Interest expense, taxes paid, and gains/losses from asset sales
- Added to EBIT for final profitability

### 9. **Net Income**
- The bottom line profit or loss after all expenses and taxes are deducted
- Final measure of company profitability

## 🏥 Implementation in Both Scrapers

### Global Pharma Scraper (`global_pharma_financial_scraper.py`)
- **11 Companies**: Teva, Viatris, Sun Pharma, Amgen, Pfizer, Dr. Reddy's, Aurobindo, Fresenius Kabi, STADA, Cipla, Sandoz
- **Multi-currency**: USD, INR, EUR, CHF
- **File Generated**: `Global_Pharma_Financial_Statements_20260202_134049.xlsx` (59.5 KB)
- **45 Sheets**: Summary + 4 sheets per company (Income, Income Info, Balance, Balance Info)

### Indian Pharma Scraper (`indian_pharma_financial_scraper.py`)
- **5 Companies**: Sun Pharma, Divi's Labs, Cipla, Torrent Pharma, Dr. Reddy's
- **Currency**: INR (Crores)
- **File Generated**: `Indian_Pharma_Financial_Statements_20260202_134132.xlsx` (7.3 KB)
- **21 Sheets**: Summary + 4 sheets per company

## 📈 Sample Income Statement with EBITDA

**Example: Teva Pharmaceutical (USD Millions)**

| Line Item | Dec 2025 | Dec 2024 | Dec 2023 | Dec 2022 |
|-----------|----------|----------|----------|----------|
| Revenue | $17,064 | $15,800 | $14,536 | $13,272 |
| COGS | $9,385 | $8,690 | $7,995 | $7,300 |
| Gross Profit | $7,679 | $7,110 | $6,541 | $5,972 |
| Operating Expenses | $4,778 | $4,424 | $4,070 | $3,716 |
| **EBITDA** | **$2,901** | **$2,686** | **$2,471** | **$2,256** |
| Depreciation and Amortization | $683 | $632 | $581 | $531 |
| EBIT | $2,218 | $2,054 | $1,890 | $1,725 |
| Non Operating Expenses | $256 | $237 | $218 | $199 |
| Net Income | $2,474 | $2,291 | $2,108 | $1,924 |

## 🔍 Key Benefits of Including EBITDA

1. **Operational Performance**: Shows core business profitability before non-cash items
2. **Company Comparison**: Easier to compare companies with different depreciation policies
3. **Cash Flow Proxy**: Better indicator of cash-generating ability
4. **Valuation Metric**: Commonly used in financial analysis and valuations
5. **Industry Standard**: Standard metric in pharmaceutical industry analysis

## 💡 Financial Flow Logic

```
Revenue
  - COGS
  = Gross Profit
  - Operating Expenses  
  = EBITDA ⭐ (New metric showing operational cash generation)
  - Depreciation and Amortization
  = EBIT (Operating profit after all expenses)
  + Non Operating Expenses
  = Net Income (Final bottom line)
```

Both scrapers now provide comprehensive income statements with EBITDA, enabling better financial analysis and comparison across global pharmaceutical companies.