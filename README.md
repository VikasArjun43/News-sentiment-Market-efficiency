# Financial News Sentiment & Market Efficiency

This project analyzes whether financial news sentiment is related to short-term and medium-term stock returns for major Indian companies.

## Objective
To test whether headline-level financial news sentiment explains stock price movement across different time horizons.

## Methodology
- Scraped financial news headlines using Google News RSS
- Applied FinBERT (finance-specific NLP model) for sentiment analysis
- Converted sentiment outputs into numerical scores
- Retrieved stock price data using Yahoo Finance
- Computed:
  - 5-day stock returns
  - 1-month stock returns
- Tested relationship using correlation and hypothesis testing
- Visualized sentiment vs returns

## Key Findings
- Sentiment showed moderate correlation with 5-day returns
- Correlation increased for 1-month returns
- Results suggest that qualitative information may be absorbed gradually by markets rather than immediately

## Tools & Libraries
- Python
- FinBERT (Transformers)
- Pandas
- BeautifulSoup
- yFinance
- SciPy
- Matplotlib

## Files
- `sentiment_finbert_analysis.ipynb` – Main analysis notebook

## Author
Vikas Arjun Pragada
