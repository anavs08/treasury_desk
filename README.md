# U.S. Treasury Desk

[Open in Google Colab](https://colab.research.google.com/github/anavs08/treasury_desk/blob/main/treasury_desk.ipynb) · [View the notebook on GitHub](treasury_desk.ipynb)

During my time on the trading floor, I became particularly interested in rates and relative value trading. While putting together a trade pitch on the 3s5s7s Treasury butterfly, I spent a lot of time looking at how the 5-year Treasury was trading relative to the 3-year and the 7-year.

I wanted to keep following those moves throughout the day, so I built this dashboard in Python. It lets me follow the spreads I’m interested in alongside the rest of the Treasury curve, futures prices and the auction calendar.

## How I look at the 3s5s7s butterfly

Say the 5-year yield is up 5 basis points on the day. The first thing I’d want to know is how much the 3-year and 7-year moved. If they’re up 2 and 4 basis points respectively, the 5-year has cheapened relative to both wings. How much it’s cheapened depends on how I weight them.

| 3s5s7s butterfly | Calculation using changes in basis points | Change |
| --- | --- | ---: |
| Equal wings | `2 × 5 − 2 − 4` | +4.00 bp |
| 32/68 weighted wings | `5 − 0.32 × 2 − 0.68 × 4` | +1.64 bp |

The equal-wing formula counts the 5-year move twice, so I divide the 4 bp result by two to put both measures on the same scale. On that basis, the 5-year cheapened by **2 bp** relative to the average of the wings and **1.64 bp** relative to the 32/68 mix.

These are yield comparisons. When I’m looking at how to size a trade, I switch to **DV01** to see the estimated dollar impact of a one-basis-point move. That view covers two-leg curve trades and compares two ways of sizing a 2s5s10s butterfly.

## Running the dashboard

Open the notebook in [Colab](https://colab.research.google.com/github/anavs08/treasury_desk/blob/main/treasury_desk.ipynb) and select **Runtime → Run all**. The dashboard opens on **Spreads**. Use **Refresh** to pull a new snapshot.

To run it locally, use a Python environment and run these commands from the repository root.

```bash
python -m pip install jupyterlab ipywidgets plotly "pandas>=2.1" numpy requests jinja2 anywidget
python -m jupyterlab treasury_desk.ipynb
```

Run all cells in order. GitHub displays the source. Interactive charts and controls require a running notebook.

## What’s in the dashboard

| View | What to look for |
| --- | --- |
| Cash | Yields from 1 month to 30 years, session changes and flags for conflicting quote signs |
| Spreads | Five curve spreads, 2s5s10s and 3s5s7s butterflies, and the 32/68 weighted 3s5s7s butterfly |
| DV01 | Par-bond DV01 per $1 million, two-leg hedge ratios and two ways to weight the wings of a 2s5s10s butterfly |
| Futures | Six Treasury futures contracts with price changes, volume and session ranges |
| Auctions | Upcoming auctions and results from the past 14 days, including bid-to-cover and bidder allocations |
| Pre-Market / Signals | Session direction, level, slope and curvature, upcoming supply and cash/futures divergences |

## Data and assumptions

I use CNBC for cash yields and Treasury futures quotes and TreasuryDirect for auction data. Both feeds require an internet connection. Quotes can be delayed or missing, so it’s worth checking timestamps before comparing moves across markets.

For DV01, I approximate each Treasury as a par bond using its yield and maturity. That gives me a starting point for sizing a trade. The calculation leaves out the specific bond’s coupon, settlement date and financing costs.
