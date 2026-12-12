# Electricity Rate Tracker

Daily electricity supply rates from [EnergySwitch MA](https://energyswitchma.gov), comparing each city's utility basic service rate (National Grid or Eversource) with the cheapest supplier offer.

**Last updated:** December 11, 2026

## Today's savings

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/savings-dark.svg">
  <img src="charts/savings.svg" alt="Bar chart: how many cents per kWh less the cheapest supplier offer costs than the utility's basic service in each city today">
</picture>

| City | Utility | Basic service | Cheapest offer | Cheapest supplier | Savings | Cheapest non-town-program offer | Supplier | Savings |
|---|---|---:|---:|---|---:|---:|---|---:|
| Winthrop | National Grid | 17.185¢ | 12.910¢ | Town of Winthrop Community Electricity | 4.275¢ | 14.100¢ | CleanChoice Energy | 3.085¢ |
| Winchester | Eversource | 17.323¢ | 13.120¢ | Town of Winchester: WinPower | 4.203¢ | 14.100¢ | CleanChoice Energy | 3.223¢ |
| Waltham | Eversource | 17.323¢ | 13.200¢ | Town of Waltham Community Electricity | 4.123¢ | 14.100¢ | CleanChoice Energy | 3.223¢ |
| Somerville | Eversource | 17.323¢ | 13.220¢ | City of Somerville Community Choice Electricity | 4.103¢ | 14.100¢ | CleanChoice Energy | 3.223¢ |
| Stoneham | Eversource | 17.323¢ | 13.360¢ | Town of Stoneham Community Electricity Aggregation | 3.963¢ | 14.100¢ | CleanChoice Energy | 3.223¢ |
| Arlington | Eversource | 17.323¢ | 13.380¢ | Town of Arlington Community Electricity | 3.943¢ | 14.100¢ | CleanChoice Energy | 3.223¢ |
| Brookline | Eversource | 17.323¢ | 13.400¢ | Town of Brookline Green Electricity | 3.923¢ | 14.100¢ | CleanChoice Energy | 3.223¢ |
| Malden | National Grid | 17.185¢ | 13.345¢ | Malden Community Electricity | 3.840¢ | 14.100¢ | CleanChoice Energy | 3.085¢ |
| Woburn | Eversource | 17.323¢ | 13.495¢ | City of Woburn Community Electricity | 3.828¢ | 14.100¢ | CleanChoice Energy | 3.223¢ |
| Quincy | National Grid | 17.185¢ | 13.394¢ | City of Quincy Community Electricity | 3.791¢ | 14.100¢ | CleanChoice Energy | 3.085¢ |
| Boston | Eversource | 17.323¢ | 13.644¢ | City of Boston Community Choice Electricity Program | 3.679¢ | 14.100¢ | CleanChoice Energy | 3.223¢ |
| Cambridge | Eversource | 17.323¢ | 13.770¢ | Cambridge Community Electricity | 3.553¢ | 14.100¢ | CleanChoice Energy | 3.223¢ |
| Medford | National Grid | 17.185¢ | 13.720¢ | City of Medford Community Electricity Aggregation | 3.465¢ | 14.100¢ | CleanChoice Energy | 3.085¢ |
| Burlington | Eversource | 17.323¢ | 14.100¢ | CleanChoice Energy | 3.223¢ | 14.100¢ | CleanChoice Energy | 3.223¢ |
| Chelsea | Eversource | 17.323¢ | 14.100¢ | CleanChoice Energy | 3.223¢ | 14.100¢ | CleanChoice Energy | 3.223¢ |
| Everett | National Grid | 17.185¢ | 14.100¢ | CleanChoice Energy | 3.085¢ | 14.100¢ | CleanChoice Energy | 3.085¢ |
| Melrose | National Grid | 17.185¢ | 14.100¢ | CleanChoice Energy | 3.085¢ | 14.100¢ | CleanChoice Energy | 3.085¢ |
| Revere | National Grid | 17.185¢ | 14.100¢ | CleanChoice Energy | 3.085¢ | 14.100¢ | CleanChoice Energy | 3.085¢ |
| Saugus | National Grid | 17.185¢ | 14.100¢ | CleanChoice Energy | 3.085¢ | 14.100¢ | CleanChoice Energy | 3.085¢ |

Rates are in cents per kWh. Savings is basic service minus the offer; a negative number would mean basic service is cheaper. The non-town-program columns leave out the town's own electricity program (municipal aggregation), showing the best deal from a regular supplier.

## Rate history

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/all-cities-dark.svg">
  <img src="charts/all-cities.svg" alt="Small charts, one per city, of the utility basic service rate and the cheapest supplier rate over time">
</picture>

Larger chart for one city: [Winthrop](charts/winthrop.svg) · [Winchester](charts/winchester.svg) · [Waltham](charts/waltham.svg) · [Somerville](charts/somerville.svg) · [Stoneham](charts/stoneham.svg) · [Arlington](charts/arlington.svg) · [Brookline](charts/brookline.svg) · [Malden](charts/malden.svg) · [Woburn](charts/woburn.svg) · [Quincy](charts/quincy.svg) · [Boston](charts/boston.svg) · [Cambridge](charts/cambridge.svg) · [Medford](charts/medford.svg) · [Burlington](charts/burlington.svg) · [Chelsea](charts/chelsea.svg) · [Everett](charts/everett.svg) · [Melrose](charts/melrose.svg) · [Revere](charts/revere.svg) · [Saugus](charts/saugus.svg)

## How this works

- `scrape.py` collects each city's offers every morning and adds them to `data/rates.csv`.
- `make_charts.py` rebuilds this README and the charts from that file.
- Basic service is the rate for the period that covers each day.
- The cheapest offer leaves out basic service. Cities are ordered by today's savings.

_This file is generated automatically. Edits made by hand will be overwritten._
