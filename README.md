# Airline Treasury Command Center

An interactive portfolio project by **Ehsan Ullah** modelling how an airline treasury team monitors liquidity, trapped cash, market risk, payment settlement, and compliance readiness in one place.

## What it does

Eight tabs, all driven by one live model:

- **Overview** — executive summary, policy alerts (Action / Watch / Info), and headline indicators against treasury policy.
- **13-week liquidity** — rolling cash forecast from run-rate receipts and payments plus one-off events (debt service, aircraft pre-delivery payments, tax), with stress presets for airspace closure, fuel spike, currency devaluation, card-acquirer holdback, and severe demand shock. Moving a lever switches to a custom scenario.
- **Trapped funds** — cash by country and currency, split into Free, Delayed, and Blocked.
- **Hedging & risk** — fuel hedge cover, currency value-at-risk, and floating-rate debt checked against policy.
- **Payments & settlement** — payment mix, blended acceptance cost, BSP/CASS/acquirer settlement speed, target-mix savings, and cash released from faster settlement.
- **Compliance & MAR** — e-invoicing, tax/regulatory obligations, and Modern Airline Retailing ticket-to-order readiness.
- **Policy & limits** — editable treasury-policy limits with a live scorecard.
- **Data & method** — CSV template and browser-local import, scenario save/reload, reset to sample, and the calculation method.

Stress levers recalculate the forecast, KPIs, gauges, alerts, and policy scorecard together. Balances, FX exposures, payment mix, and obligations are editable in the browser.

## Run it

Open `index.html` in any browser — it is a single self-contained file with no build step and no backend. It also works as-is on GitHub Pages (Settings → Pages → deploy from `main`).

On Streamlit Community Cloud, deploy this repo with main file path `streamlit_app.py`; it serves the same `index.html` full-page.

## Data note

All figures are illustrative sample data for a fictional network carrier. Limits, obligation dates, and forecasts are driver-based demonstrations, not financial advice or a real airline's position.
