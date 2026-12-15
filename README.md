# High-frequency lead–lag research with the Hayashi–Yoshida estimator

This research tests whether directional dependence between asynchronously observed prices predicts short-horizon movements in another asset, and whether a quote-based trading rule can overcome transaction costs. A negative result is an acceptable outcome.

## Research design

- **Data:** Historical bid/ask quote updates for 12 US equity-linked instruments from Dukascopy, accessed using `dukascopy-node`. These are **broker quotes**, not consolidated US exchange trades, depth-of-book data, or guaranteed executable prices.
- **Session:** Full NYSE regular trading hours, using the exchange calendar, including early closes.
- **Periods:** Development August–September 2026, validation October 2026, fixed-rule final test November 2026.
- **Method:** Normalized lag-shifted Hayashi–Yoshida covariation contrast on log mid-price returns. A positive shift of instrument A timestamps tests whether A leads B. A peak is an association, **not proof of causality, statistical significance, or tradable alpha**.
- **Discovery:** Screen 66 unordered pairs and a predefined lag grid. Select fixed pair/lag candidates on development observations, check fixed relationships on validation, and select trading thresholds and horizons on validation only.
- **Trading study:** A 500 ms leader-return signal trades the follower when its previous 15-minute HY estimate favors the selected direction. The HY gate is updated every 5 minutes using only information before the update. Execution uses the first later follower quote, with modeled 100 ms delay and maximum quote wait of 500 ms. Each trade is closed at the next quote following its holding horizon.
- **Economic assessment:** Bid/ask executions, plus an assumed 0.25 bp per side for extra costs. Short and long positions use opposite quotes. Results use a fixed $10,000 illustrative trade notional, with no compounding, financing, borrow costs, market impact, or exchange order-fill reconstruction.
- **Final analysis:** Out-of-sample comparison against the same unfiltered signal, cost sensitivity and delay sensitivity. No formal multiple-testing-adjusted inference is claimed.

## Reproduction

1. Install Python and Node.js (including `npx`).
2. Install Python dependencies with `pip install -r requirements.txt`.
3. Open `Hayashi_Yoshida_Research.ipynb` and execute its cells in order. The notebook handles quote collection and analysis.
4. Review the printed data-quality table, fixed-lag validation, and final test results before interpreting results. **The code rejects incomplete quote sessions** instead of silently treating them as full trading days. An unavailable broker feed can therefore prevent an analysis run, rather than lead to invented prices.

The first run downloads historical data by week and saves validated daily Parquet files under `data/ticks/`. Analysis artifacts are saved to `outputs/hayashi_yoshida/`. Subsequent runs reuse existing files when inputs and settings match. Generated data, cached results and notebook checkpoints are excluded from Git.

## Data-quality rules

For each instrument-day the notebook requires at least 1,000 quotes, observations in at least 80% of 15-minute regular-session bins, and a first and last quote within 30 minutes of the session boundaries. These transparent thresholds reduce the risk of treating a partial session as a full one. They do not prove that the broker's prices reflect an exchange's executable order book.

## Interpretation and limitations

The Hayashi–Yoshida interval-overlap computation is independently checked against a direct calculation on synthetic asynchronous observations. The date split guards against reusing the final test to choose a pair or lag, though the pair search creates substantial multiple-comparison risk. The results are **exploratory research, not a deployable trading strategy**. Any economic gain remains conditional on the broker quotes, assumed latency, costs, and unmodeled liquidity or short-sale restrictions.

The downloadable notebook intentionally contains no precomputed synthetic-data findings as empirical results. Published findings should be based on a complete historical run and its actual outputs.

## References

- Hayashi, T., and Yoshida, N. (2005). [On covariance estimation of non-synchronously observed diffusion processes](https://doi.org/10.3150/bj/1116340299).
- Hoffmann, M., Rosenbaum, M., and Yoshida, N. (2013). [Estimation of the lead-lag parameter from non-synchronous data](https://doi.org/10.3150/11-BEJ407).
- [dukascopy-node tick-data documentation](https://www.dukascopy-node.app/downloading-tick-data).
- [pandas-market-calendars documentation](https://pandas-market-calendars.readthedocs.io/en/latest/usage.html).
