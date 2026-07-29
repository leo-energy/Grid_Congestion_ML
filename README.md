### `Grid_Congestion_ML/README.md`

```markdown
# Grid Congestion & Price Spike Prediction

## Overview
This repository focuses on predicting grid congestion events and price spikes in European electricity markets, with a particular emphasis on the Netherlands (TenneT) bidding zone.

## Research Context
Part of a doctoral program investigating digital platform innovation for Flexibility-as-a-Service (FaaS). This work addresses the operational challenge of anticipating localized grid constraints that create arbitrage opportunities for Battery Energy Storage Systems (BESS).

## Key Features
- **Cross-market correlation analysis** for congestion detection
- **Negative price regime classification**
- **Structural break detection** (2022 energy crisis, 2025 grid incidents)
- **SHAP-based feature attribution** for driver identification

## Methodology

### Data Source
- ENTSO-E Transparency Platform (2018-2025)
- Hourly resolution
- Three interconnected markets: NL, ES, PT

### Key Metrics
| Metric | NL | ES | PT |
|--------|----|----|-----|
| Mean Price (EUR/MWh) | 91.39 | 79.32 | 79.79 |
| Std Dev | 87.33 | 60.58 | 60.42 |
| Min Price | -500.00 | -15.00 | -5.00 |
| Negative Hours | 1,560 | — | — |

### Correlation Matrix
| | Price_NL | Price_ES | Price_PT |
|---|----------|----------|----------|
| Price_NL | 1.000 | 0.702 | 0.701 |
| Price_ES | 0.702 | 1.000 | 0.995 |
| Price_PT | 0.701 | 0.995 | 1.000 |

## Key Insights

### Price Inertia
- Lag1_NL explains ~95% of variance
- Short-term price persistence enables accurate forecasting

### Negative Price Triggers
- Nocturnal windows (00:00-05:00)
- High renewable penetration + low demand
- Structural surpluses from offshore wind

### Policy Implications
- Dynamic network tariffs could reward BESS charging during negative price events
- Cross-border coordination (Iberian-North Sea) can reduce gas peaker reliance

## Repository Structure
