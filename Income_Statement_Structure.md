# Income Statement Structure for Indian Pharma Companies

## Standard Income Statement Format

The income statement now follows the exact structure you requested:

### 1. **Revenue (Sales)**
- **Definition**: Total money earned from selling goods or services
- **For Pharma**: Sales of pharmaceutical products, APIs, formulations

### 2. **Cost of Goods Sold (COGS)**
- **Definition**: Direct costs attributable to the production of goods sold
- **For Pharma**: Raw materials, manufacturing costs, direct labor

### 3. **Gross Profit**
- **Calculation**: Revenue - COGS
- **Significance**: Shows profitability before operating expenses

### 4. **Operating Expenses**
- **Definition**: Costs required to run the business
- **Includes**: Rent, salaries, marketing, utilities, R&D expenses

### 5. **Depreciation and Amortization**
- **Definition**: Non-cash expenses allocating the cost of assets over their useful life
- **For Pharma**: Equipment depreciation, patent amortization

### 6. **Operating Income (EBIT)**
- **Calculation**: Gross Profit - Operating Expenses - Depreciation
- **Definition**: Earnings before interest and taxes
- **Significance**: Core business profitability

### 7. **Non-Operating Expenses/Income**
- **Definition**: Interest expense, taxes paid, and gains/losses from asset sales
- **Includes**: Interest income, interest expense, other income/expenses

### 8. **Net Income**
- **Calculation**: Operating Income + Non-Operating Income
- **Definition**: The bottom line profit or loss after all expenses and taxes are deducted
- **Significance**: Final profitability measure

## Excel Output Structure

### File Generated: `Top_Indian_Pharma_Companies_Financial_Statements_[timestamp].xlsx`

### Sheets Created:
- **Summary**: Overview of all 5 companies
- **Individual Company Sheets**: 
  - `Sun_Income` - Sun Pharma income statement
  - `Sun_Balance` - Sun Pharma balance sheet
  - `Sun_Info` - Company details with line item explanations
  - *(Similar for all 5 companies)*

### Key Features:
- ✅ **Separate sheets** for income statement and balance sheet
- ✅ **Latest financial year** data (March 2026, 2025, 2024, 2023)
- ✅ **Standard format** with exact line items you requested
- ✅ **Indian context** - March year-end, INR Crores
- ✅ **Detailed explanations** in company info sheets

## Top 5 Indian Pharma Companies Included:

1. **Sun Pharmaceutical Industries** (₹3,79,000 Cr) - Largest
2. **Divi's Laboratories** (₹1,62,000 Cr) - APIs specialist
3. **Cipla Limited** (₹1,27,000 Cr) - Respiratory focus
4. **Torrent Pharmaceuticals** (₹1,21,000 Cr) - Cardiovascular
5. **Dr. Reddy's Laboratories** (₹1,04,000 Cr) - Generics leader

## Usage:
```bash
# All companies, both statements
python indian_pharma_scraper.py

# Only income statements
python indian_pharma_scraper.py --statement income

# Top 3 companies only
python indian_pharma_scraper.py --companies 3
```

This structure clearly separates income statements (showing profitability over time) from balance sheets (showing financial position at a point in time), exactly as you requested.