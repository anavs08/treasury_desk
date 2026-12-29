# U.S. Treasury Desk

I built this [interactive Python dashboard](treasury_desk.ipynb) to track the U.S. Treasury curve and explore relative value across maturities. It combines cash yields, Treasury futures and auction results with tools for analyzing curve moves and sizing hedges by DV01, the estimated dollar impact of a one-basis-point change in yield.

## Example · Is the 5-year moving with its neighbors?

Consider a session in which the 3-year yield rises 2 basis points, the 5-year rises 5 and the 7-year rises 4. The **Spreads** view shows two ways to read the same move.

| 3s5s7s butterfly | Calculation using changes in basis points | Change |
| --- | --- | ---: |
| Equal wings | `2 × 5 − 2 − 4` | +4.00 bp |
| 32/68 weighted wings | `5 − 0.32 × 2 − 0.68 × 4` | +1.64 bp |

In this example, the 5-year yield rose 1.64 bp more than the weighted average of its neighbors. The equal-wing formula gives the 5-year leg twice the weight. Dividing its result by two puts both measures on the same scale, giving 2.00 bp versus 1.64 bp. The weights here apply to yield changes. The **DV01** view calculates hedge sizes separately.

## Run the dashboard

Download `treasury_desk.ipynb`, open it in [Google Colab](https://colab.research.google.com/) using **File → Upload notebook**, then select **Runtime → Run all**. A CPU runtime is sufficient. The dashboard opens on **Spreads**. Select **Refresh** to request a new snapshot.

For a local session, run these commands in a Python environment from the repository root.

```bash
python -m pip install jupyterlab ipywidgets plotly "pandas>=2.1" numpy requests jinja2 anywidget
python -m jupyterlab treasury_desk.ipynb
```

Run all cells in order. GitHub displays the source. Interactive charts and controls require a running notebook.

## Dashboard views

| View | What to look for |
| --- | --- |
| Cash | Yields from 1 month to 30 years, session changes and flags for conflicting quote signs |
| Spreads | Five curve spreads, 2s5s10s and 3s5s7s butterflies, and the 32/68 weighted 3s5s7s butterfly |
| DV01 | Par-bond DV01 per $1 million, two-leg hedge ratios and two ways to weight the wings of a 2s5s10s butterfly |
| Futures | Six Treasury futures contracts with price changes, volume and session ranges |
| Auctions | Upcoming auctions and results from the past 14 days, including bid-to-cover and bidder allocations |
| Pre-Market / Signals | Session direction, level, slope and curvature, upcoming supply and cash/futures divergences |

## Data and assumptions

The notebook requests quotes from CNBC and auction data from TreasuryDirect. It needs internet access. Quotes can be delayed or missing, and changes to either source may interrupt a refresh. The session diagnostics describe observed moves. The DV01 estimates use par bonds and omit security-specific coupons, settlement and financing costs.
