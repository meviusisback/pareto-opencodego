<img src="assets/icon.svg" width="64" height="64" alt="">

# pareto-opencodego

An interactive value atlas for **OpenCode Go** models: token prices, per-model monthly allowance, Artificial Analysis intelligence scores, and the Pareto frontier between price and intelligence.

Open `index.html` in a browser. It is a single self-contained file with the catalog snapshot embedded.

## What it shows

- **Cost vs. intelligence** scatter with the Pareto frontier, the dominated region, and a `$0` lane for free models. X axis toggles between cache-aware cost per request and $/1M; Y axis toggles between AA intelligence and allowance.
- **AA Intelligence Index** as the capability axis (highest published effort per model), with unrated models marked `n/r` and excluded from the frontier. Skills chips (reasoning, tools, modalities, context) are documented catalog attributes, separate from the score.
- **Requests per 5 hours** from OpenCode's own Go console estimates, with the average request token profile (fresh input / cached input / output) billed at input, cache-read and output prices.
- **Allowance ladder**: how many models sit at $15, $20, $60, $200, and so on for the selected plan.
- **Included tokens** per month (allowance ÷ blended price), a request ladder, and a sortable table of every model, free ones included.
- Per-model detail: description, AA score and source link, skills, prices, tiered/peak-hour pricing, and **documented data retention** (0-day, 30/55-day, or Not ZDR).

Controls: switch between **Go ($10)**, **Go Plus ($40)** and **Go Teams ($20/member)**; change the input/output workload mix; add cache hits; toggle high-context pricing; switch the chart between capability and allowance, and between cost per request and $/1M.

## Data

Snapshot from the live OpenCode Go catalog (`https://opencode.ai/inference/go/v1/models`) and the [Go usage docs](https://opencode.ai/v2/docs/console/go/), taken 14 Dec 2026. The raw chat-model snapshot is in [`data/models.json`](data/models.json).

Allowance is per model if it is the only model used, and all paid models share one allowance. 5-hour limit = 20% of monthly, weekly limit = 50%. Prices are USD per 1M tokens. Retention comes from the docs privacy table, not the catalog's `zdr` flag. Request estimates and average request profiles come from the Go console bundle (`requests`, `plusRequests`, `teamsRequests` and the per-model token profile). Intelligence scores come from [Artificial Analysis](https://artificialanalysis.ai/) (Intelligence Index v5.0.2), captured the same day; `≈` marks an approximate variant match.

To refresh, re-fetch the models endpoint and rebuild `data/models.json` with the same fields, then replace the `MODELS` array in `index.html`.
