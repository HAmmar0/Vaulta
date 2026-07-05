# Vaulta Architecture v1.0

## Approach
Flutter app with clean architecture, offline-first storage, and independent engines.

## Structure
```text
vaulta/
├── apps/mobile/
├── packages/design_system/
├── packages/portfolio_engine/
├── packages/market_engine/
├── packages/currency_engine/
├── packages/storage/
├── packages/shared/
└── docs/
```

## Engines
### Portfolio Engine
- Net worth
- Allocation
- Profit / loss
- Drill-down / Explain My Numbers

### Market Engine
- Crypto prices
- Global gold prices
- Egypt gold prices
- FX rates

### Currency Engine
- Multi-currency conversion
- USD, EGP, SAR priority
- Decimal-safe calculations

### Transaction Engine
- Buy
- Sell
- Deposit
- Withdraw
- Transfer
- Edit history

## Rules
- UI never calculates financial results.
- Dashboard only displays results from engines.
- No `double` for financial calculations.
- Use Money object everywhere.
