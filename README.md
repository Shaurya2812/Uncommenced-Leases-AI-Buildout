# The AI  Build-Out obligations not accounted for (moving beyond CapEx Headlines)

**What capex and debt leave out when comparing the biggest AI spenders**

Microsoft, Alphabet, Amazon, Meta and Oracle are usually compared by how much they spend on data centres i.e. their CapEx buildout (For AI). That misses out on a crucial link: leases they have signed but that have not started yet. Under US accounting rules (ASC 842), these are disclosed in the footnotes and do not appear on the balance sheet until the lease begins.

This project measures those commitments against each firm's cash flow and asks a simple question:

> Do the firms that look most stretched (i.e. carry the most financial burden) on capex still look most stretched once unstarted leases are counted?

## Main result

Not really. Amazon and Meta switch ranks. By analysing just headline capex, Amazon looks more stretched than Meta. On accounting the leases each has signed but not started (*uncommenced leases*), the tables are turned (the ranking of financial burden switches). Adding debt alone thus, does not change the order.

![Two panels. A: Marimekko chart of debt and uncommenced leases as a multiple of operating cash flow for five firms, led by Oracle (8.8x) and Meta (3.3x). B: heatmap of each firm's rank by capex, by debt, and as a growing share of the leases is counted. Meta rises from fourth to second, Amazon falls from second to fourth.](chart.png)

| Firm | Capex / cash flow | Rank | (Debt + unstarted leases) / cash flow | Rank |
|---|---|---|---|---|
| Oracle | 1.61 | 1 | 8.80 | 1 |
| Meta | 0.78 | 4 | 3.30 | 2 |
| Microsoft | 0.69 | 5 | 2.07 | 3 |
| Amazon | 1.28 | 2 | 2.05 | 4 |
| Alphabet | 0.89 | 3 | 1.43 | 5 |

*Operating cash flow and capex over four quarters. Balance sheet dates: 30 September 2026; Oracle 31 August 2026. Leases at face value, debt before subtracting cash. Microsoft and Amazon are practically tied (minuscule difference)*

## Other findings

- **Capex growth has a structural break.** Average growth rose from 4% to about 16% per quarter, with an estimated break in 2024Q1 (p between 0.02 and 0.03 in the stricter tests).
- **The five firms together outspent their cash flow** in 2026Q3, for the first time in the sample.
- **Unstarted leases total USD 1.3 trillion**, more than twice the firms' debt of USD 556 billion.
- **The broad credit market shows no reliable reaction** to these firms' results or capex. 22 of the 45 results days coincide with Fed news or a jobs report, and the initial reaction is no longer significant without them. A small reaction cannot be ruled out.
- **Exploratory:** Oracle and Meta, which have the heaviest lease burden, also saw their new seven-year bonds widen most in 2026. This covers four firms, so it is a pattern and not a definitive proof.

## Methods

| Question | Method |
|---|---|
| Did capex growth change, and when? | ADF and KPSS tests, then a sup-F (Quandt-Andrews) break test with bootstrap p-values |
| Does the broad market react to results? | Rigobon-Sack event study, Anderson-Rubin confidence sets, Holm-penalty correction |
| Is it really company news? | Results days near Fed statements and jobs reports removed, followed by a power check |
| Does credit react to capex? | OLS with clustered errors and a permutation test |
| How large is the hidden commitment? | Debt and unstarted leases divided by operating cash flow, with several discount weights to remove scope of selection bias |
| Does it line up with bond spreads? | Market-adjusted change in new-issue spreads, compared by rank correlation |

## Run it

The notebook was written with Python 3.13. It needs statsmodels 0.15 or later.

```bash
pip install jupyter yfinance pandas numpy scipy matplotlib "statsmodels>=0.15" requests beautifulsoup4
jupyter notebook AI_Hidden_Debt3.ipynb
```

1. The SEC asks automated users to identify themselves. In Section 2, put your own name and email in the `headers` line.
2. Choose **Run All**. An internet connection (a stable one at that) is needed.

The notebook downloads its data and saves it as `prices.csv`, `market.csv`, `macro.csv`, `capex.csv` and `ocf.csv`. Yahoo Finance can revise its prices, hence small differences are possible.

## Data

| Data | Source |
|---|---|
| Capex, operating cash flow, results dates | SEC EDGAR |
| Debt and lease commitments | 10-Q filings, entered manually - the notebook checks that each figure for the latest quarter appears in the filing |
| Share and ETF prices | Yahoo Finance |
| Baa spread, 10-year Treasury yield, VIX | FRED |
| New-issue bond spreads | [Yield Theory](https://www.yieldtheory.app/research/hyperscaler-bond-issuance), compiled from SEC pricing sheets |
| Average bond spreads and ratings | [FTSE Russell](https://www.lseg.com/en/insights/ftse-russell/ais-borrowing-boom-what-it-means-for-bond-indices) |

The sample ends on 24 December 2026.

## Limitations

- **Sample Size limitation** The ratios describe these firms. The bond comparison uses only four, too few for any conclusion about cause.
- **The bond pattern was noticed before the measure was built**, so it needs testing on other companies.
- **Leases are not the same as debt.** Terms differ between firms, and some of Microsoft's leases are conditional.
- **Credit ratings order the firms at least as well** as unstarted leases do.
- **Spreads and ratings come from third parties** and are not checked by the code.

A proper test would follow 30 to 50 companies that sign data centre leases, quarter by quarter.

## Related reading

- [BIS Quarterly Review, March 2026](https://www.bis.org/publ/qtrpdf/r_qt2603u.htm): on- and off-balance-sheet borrowing for AI
- [Federal Reserve Financial Stability Report, November 2026](https://www.federalreserve.gov/publications/files/financial-stability-report-20261113.pdf)
- [ECB Financial Stability Review, November 2026, Box 3](https://www.ecb.europa.eu/press/financial-stability-publications/fsr/focus/2026/html/ecb.fsrbox202611_03~4fd1449eaa.en.html)

These cover the totals. This project looks at what the commitments change when the firms are compared one by one.

## Acknowledgements

AI and CoPilot (VS Code) have been used at times assist with the syntax and LaTeX based equations. Interacting with academicians across social media platforms for econometric methodology has also been incredibly helpful.

*For research and education only (in hopes to explore internships/analyst-level opportunities). Not investment advice.*
