# DATA 340 Final Project: Building a Balanced BCG Portfolio

Data mining project for DATA 340 (Data Mining) at Augustana College, Fall 2026. Built in Orange.

## Research question
Which 16 companies should be selected for a balanced Boston Consulting Group (BCG) growth-share portfolio, with four from each quadrant?

## Data
- Quarterly performance records (20 quarters, 5 years) per company, from a provided Excel workbook
- 1,290 quarterly records initially, 1,280 records for 64 companies after cleaning
- Variables: company, industry, revenue, profits, costs, customer satisfaction, market share, growth potential, stock price

## Approach
1. **Discovery:** defined the question and scope
2. **Pre-processing:**
   - Removed 10 corrupted single-record entries and standardized inconsistent company names
   - Addressed missing financial and industry values and investigated invalid percentage values
   - Aggregated quarterly data to company-level averages
   - Categorized revenue, profit, cost, customer satisfaction, and stock price as Low, Medium, or High using percentile thresholds
   - Standardized market share and growth potential with Z-scores
3. **Data mining:** hierarchical clustering, K-Means, and DBSCAN, plus two classification trees predicting Stock Price Ranking with different sets of predictors
4. **Post-processing and communication:** compared results and selected the portfolio

## Results

| Method | Clusters | Silhouette score |
|---|---|---|
| Hierarchical clustering | 4 | 0.5093 overall |
| K-Means | 5 | 0.460 to 0.623 per cluster |
| DBSCAN | 2 (3 noise points) | 0.522 and 0.534 |

The methods found different group structures based on standardized market share and growth potential.

### Selected portfolio (16 companies)

| Category | Companies |
|---|---|
| Stars | Atlas Blockchain Services, Keystone Credit Union, Liberty Mutual Risk Partners, Atlas Private Equity |
| Cash Cows | Sterling Asset Management, Riverstone Trust Co., Horizon Health & Life, CryptoBridge Systems |
| Question Marks | BlueSky Mobile Payments, Prairie Horizon Bank, ShieldPoint Insurance, Polaris Wealth Partners |
| Dogs | Titan Global Investments, Summit Savings & Loan, CrestPoint Blockchain Solutions, Sterling Life & Health |

### Rationale
Selections are based on each company's cleaned financial performance, profitability, customer satisfaction, market share, and growth potential.
- **Stars** have relatively high market share and growth potential, offering room for continued expansion.
- **Cash Cows** have established market positions and profitable operations, supporting stability and cash generation.
- **Question Marks** offer potential future growth despite weaker market positions, and deserve selective investment and monitoring to see if they can become Stars.
- **Dogs** have lower market share and growth potential, so I chose comparatively profitable businesses with reasonable customer satisfaction. They should get cautious allocations and regular performance reviews.

Overall, the portfolio balances growth opportunities, established businesses, and higher-risk investments, with representation across all four BCG categories.

## Files
- `Beginning Data for the project.xlsx`: starting dataset
- `Orangeworkflow_needs_input_file.ows`: Orange workflow (load the dataset into the File widget)
- `DATA340_Final_Presentation_Final_Submission1.pptx`: final presentation
- `*.png`: charts and tree views used in the slides

## Tools
Orange, Excel, PowerPoint
