# Global Pharma Financial Analysis - USD Conversion

## 🌍 Multi-Currency Standardization

All financial data has been converted to **USD (US Dollars)** for easy comparison across global pharmaceutical companies.

## 💱 Current Exchange Rates (February 2, 2026)

| Currency | Rate to USD | Example |
|----------|-------------|---------|
| **USD** | 1.0000 | $1,000M = $1,000M |
| **EUR** | 1.1834 | €1,000M = $1,183M |
| **INR** | 0.01095 | ₹1,000Cr = $11M |
| **CHF** | 1.2968 | CHF1,000M = $1,297M |

## 🏥 Companies by Original Currency

### USD Companies (No Conversion Needed)
- **Teva Pharmaceutical** (Israel) - NYSE: TEVA
- **Viatris** (USA/Global) - NASDAQ: VTRS  
- **Amgen** (USA) - NASDAQ: AMGN
- **Pfizer** (USA) - NYSE: PFE

### EUR Companies (Converted: EUR × 1.1834)
- **Fresenius Kabi** (Germany) - XETRA: FRE.DE
- **STADA Arzneimittel** (Germany) - XETRA: SAZ.DE

### INR Companies (Converted: INR × 0.01095)
- **Sun Pharmaceutical** (India) - NSE: SUNPHARMA.NS
- **Dr. Reddy's Laboratories** (India) - NSE: DRREDDY.NS
- **Aurobindo Pharma** (India) - NSE: ARBP.NS
- **Cipla** (India) - NSE: CIPLA.NS

### CHF Companies (Converted: CHF × 1.2968)
- **Sandoz Group** (Switzerland) - SIX: SDZ.SW

## 📊 Sample Conversion Examples

### Sun Pharma (India) - INR to USD
**Original (INR Crores):**
- Revenue: ₹48,150 Cr
- Net Income: ₹8,667 Cr

**Converted to USD (Millions):**
- Revenue: $527M (₹48,150 × 0.01095)
- Net Income: $95M (₹8,667 × 0.01095)

### Fresenius Kabi (Germany) - EUR to USD
**Original (EUR Millions):**
- Revenue: €8,100M
- Net Income: €1,215M

**Converted to USD (Millions):**
- Revenue: $9,586M (€8,100 × 1.1834)
- Net Income: $1,438M (€1,215 × 1.1834)

### Sandoz (Switzerland) - CHF to USD
**Original (CHF Millions):**
- Revenue: CHF10,368M
- Net Income: CHF1,555M

**Converted to USD (Millions):**
- Revenue: $13,445M (CHF10,368 × 1.2968)
- Net Income: $2,017M (CHF1,555 × 1.2968)

## 📈 Excel File Output

**File Generated**: `Global_Pharma_Financial_Statements_20260202_134937.xlsx` (61.2 KB)

### Key Features:
- **45 Excel Sheets**: Summary + 4 sheets per company
- **Standardized Currency**: All amounts in USD millions
- **Conversion Transparency**: Original currency and conversion rates shown
- **Easy Comparison**: Direct comparison across all companies possible

### Summary Sheet Columns:
- Company Name & Details
- **Original Currency**: Shows source currency (USD, EUR, INR, CHF)
- **Conversion Rate**: Shows exact conversion used
- **Latest Revenue (USD)**: Standardized revenue figures
- **Latest Net Income (USD)**: Standardized profit figures

### Individual Company Sheets:
- **Income Statement**: All 9 line items in USD
- **Balance Sheet**: All balance sheet items in USD
- **Info Sheets**: Show original currency and conversion details

## 🎯 Benefits of USD Standardization

1. **Direct Comparison**: Easy to compare revenue, profits across all companies
2. **Ranking Analysis**: Clear ranking by financial metrics
3. **Investment Decisions**: Standardized metrics for portfolio analysis
4. **Market Analysis**: Industry-wide financial performance comparison
5. **Transparency**: Original currencies and conversion rates clearly documented

## 💡 Usage Examples

```bash
# Generate all companies with USD conversion
python global_pharma_financial_scraper.py

# Top 5 companies only
python global_pharma_financial_scraper.py --companies 5

# Income statements only (USD converted)
python global_pharma_financial_scraper.py --statement income
```

## 🔍 Sample Comparative Analysis

**Top 5 Companies by Revenue (USD Millions):**

| Rank | Company | Country | Original Currency | USD Revenue |
|------|---------|---------|-------------------|-------------|
| 1 | Pfizer | USA | USD | $62,640M |
| 2 | Amgen | USA | USD | $27,000M |
| 3 | Viatris | USA | USD | $18,900M |
| 4 | Teva | Israel | USD | $17,064M |
| 5 | Sandoz | Switzerland | CHF | $13,445M |

All financial data is now standardized in USD, enabling accurate cross-company and cross-border pharmaceutical industry analysis.