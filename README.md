# evcc Solar Energy Dashboards

Grafana dashboards for monitoring solar generation, grid usage, EV charging, and energy costs — built on data from [evcc](https://evcc.io/) stored in InfluxDB.

## Dashboards

### evcc Today
Live power flow and daily energy totals:
- Current power: solar, grid import/export, home load, EV charger
- Self-consumption gauge (% of solar used directly)
- Daily energy totals with cost estimate
- Efficiency gauge
- Peak solar power and energy records

<img width="828" height="764" alt="today1" src="https://github.com/user-attachments/assets/0836a43f-a2cc-4bed-9218-8d3396191217" />
<img width="819" height="352" alt="today2" src="https://github.com/user-attachments/assets/bb2f70c1-bb22-4fe7-bc89-e612b31ce71a" />

### evcc History
Day-over-day trends and cost analysis:
- Daily energy inputs (solar, grid import) and outputs (grid export, home, charger)
- Daily self-consumption percentage and energy offset
- Energy totals for any date range
- Cost summary (import cost, export revenue, net cost)
- Estimated utility bill breakdown
- Daily cost trend with cumulative net
- Solar energy year-over-year comparison

<img width="825" height="579" alt="history1" src="https://github.com/user-attachments/assets/d30e40f7-ddad-4e8c-b65b-e892626a4c65" />
<img width="819" height="627" alt="history2" src="https://github.com/user-attachments/assets/36d33f9f-ae00-4045-9ea7-a384a4d6b21a" />
<img width="856" height="743" alt="history3" src="https://github.com/user-attachments/assets/99e788f3-25a8-4380-a272-b8213af36505" />

## Prerequisites

- [evcc](https://evcc.io/) writing measurements to InfluxDB
- **InfluxDB** with Flux query language enabled
- **Grafana** 11.0+

## Required InfluxDB Measurements

These measurement names must match your evcc → InfluxDB configuration:

| Measurement | Description |
|-------------|-------------|
| `pvPower` | Solar generation (W) |
| `gridPower` | Grid power (W, positive = import, negative = export) |
| `homePower` | Home load (W) |
| `chargePower` | EV charger power (W) |

## Installation

1. In Grafana, go to **Dashboards → Import**
2. Upload or paste the JSON from `dashboards/evcc-today.json` or `evcc-history.json`
3. Select your InfluxDB datasource when prompted
4. Configure the dashboard variables (top of dashboard):

| Variable | Description | Default |
|----------|-------------|---------|
| `bucket` | InfluxDB bucket name | `tesla-energy` |
| `tz` | IANA timezone for day boundaries | `America/Chicago` |
| `import_rate` | Grid import rate ($/kWh) | `0.108376` |
| `export_rate` | Grid export credit ($/kWh) | `0.071921` |

## Setup Assumptions

These dashboards assume:
- Single solar installation (no per-inverter breakdown)
- Single EV charger
- Grid-tied system (no battery storage)
- Single site / single vehicle

## Estimated Bill Panel

The **Estimated Bill** panel in `evcc-history` includes line-item charges modeled after a specific US utility rate structure (delivery, transmission, base power, franchise fee, tax). You will need to edit the Flux queries in that panel to match your utility's rate structure.

## License

MIT
