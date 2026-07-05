# Vaulta Database Schema v1.0

## Tables

### assets
- id
- type: crypto | gold | cash
- name
- symbol
- original_currency
- created_at
- updated_at
- archived_at

### transactions
- id
- asset_id
- type: buy | sell | deposit | withdraw | transfer | adjustment
- quantity
- price_amount
- price_currency
- fee_amount
- fee_currency
- transaction_date
- notes
- created_at
- updated_at

### market_prices
- id
- asset_key
- price_amount
- price_currency
- source
- updated_at

### fx_rates
- id
- base_currency
- quote_currency
- rate
- source
- updated_at

### settings
- key
- value
- updated_at

### audit_log
- id
- entity_type
- entity_id
- action
- old_value_json
- new_value_json
- created_at

## Important Rule
Calculated values such as net worth, profit, allocation, and average cost are not stored. They are calculated by engines.
