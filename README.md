# Electricity Rate Tracker

Daily electricity supply rates from [EnergySwitch MA](https://energyswitchma.gov), comparing each city's utility basic service rate (National Grid or Eversource) with the cheapest supplier offer.

**Last updated:** December 30, 2026

## Today's savings

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/savings-dark.svg">
  <img src="charts/savings.svg" alt="Bar chart: how many cents per kWh less the cheapest supplier offer costs than the utility's basic service in each city today">
</picture>

| City | Utility | Basic service | Cheapest offer | Cheapest supplier | Savings | Cheapest non-town-program offer | Supplier | Savings |
|---|---|---:|---:|---|---:|---:|---|---:|
| Winthrop | National Grid | 17.185¢ | 12.910¢ | Town of Winthrop Community Electricity | 4.275¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ |
| Winchester | Eversource | 17.323¢ | 13.120¢ | Town of Winchester: WinPower | 4.203¢ | 13.300¢ | CleanChoice Energy | 4.023¢ |
| Waltham | Eversource | 17.323¢ | 13.200¢ | Town of Waltham Community Electricity | 4.123¢ | 13.300¢ | CleanChoice Energy | 4.023¢ |
| Somerville | Eversource | 17.323¢ | 13.220¢ | City of Somerville Community Choice Electricity | 4.103¢ | 13.300¢ | CleanChoice Energy | 4.023¢ |
| Arlington | Eversource | 17.323¢ | 13.300¢ | CleanChoice Energy | 4.023¢ | 13.300¢ | CleanChoice Energy | 4.023¢ |
| Boston | Eversource | 17.323¢ | 13.300¢ | CleanChoice Energy | 4.023¢ | 13.300¢ | CleanChoice Energy | 4.023¢ |
| Brookline | Eversource | 17.323¢ | 13.300¢ | CleanChoice Energy | 4.023¢ | 13.300¢ | CleanChoice Energy | 4.023¢ |
| Burlington | Eversource | 17.323¢ | 13.300¢ | CleanChoice Energy | 4.023¢ | 13.300¢ | CleanChoice Energy | 4.023¢ |
| Cambridge | Eversource | 17.323¢ | 13.300¢ | CleanChoice Energy | 4.023¢ | 13.300¢ | CleanChoice Energy | 4.023¢ |
| Chelsea | Eversource | 17.323¢ | 13.300¢ | CleanChoice Energy | 4.023¢ | 13.300¢ | CleanChoice Energy | 4.023¢ |
| Stoneham | Eversource | 17.323¢ | 13.300¢ | CleanChoice Energy | 4.023¢ | 13.300¢ | CleanChoice Energy | 4.023¢ |
| Woburn | Eversource | 17.323¢ | 13.300¢ | CleanChoice Energy | 4.023¢ | 13.300¢ | CleanChoice Energy | 4.023¢ |
| Everett | National Grid | 17.185¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ |
| Malden | National Grid | 17.185¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ |
| Medford | National Grid | 17.185¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ |
| Melrose | National Grid | 17.185¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ |
| Quincy | National Grid | 17.185¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ |
| Revere | National Grid | 17.185¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ |
| Saugus | National Grid | 17.185¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ | 13.290¢ | Inspire Clean Energy | 3.895¢ |

Rates are in cents per kWh. Savings is basic service minus the offer; a negative number would mean basic service is cheaper. The non-town-program columns leave out the town's own electricity program (municipal aggregation), showing the best deal from a regular supplier.

## Rate history

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/all-cities-dark.svg">
  <img src="charts/all-cities.svg" alt="Small charts, one per city, of the utility basic service rate and the cheapest supplier rate over time">
</picture>

Larger chart for one city: [Winthrop](charts/winthrop.svg) · [Winchester](charts/winchester.svg) · [Waltham](charts/waltham.svg) · [Somerville](charts/somerville.svg) · [Arlington](charts/arlington.svg) · [Boston](charts/boston.svg) · [Brookline](charts/brookline.svg) · [Burlington](charts/burlington.svg) · [Cambridge](charts/cambridge.svg) · [Chelsea](charts/chelsea.svg) · [Stoneham](charts/stoneham.svg) · [Woburn](charts/woburn.svg) · [Everett](charts/everett.svg) · [Malden](charts/malden.svg) · [Medford](charts/medford.svg) · [Melrose](charts/melrose.svg) · [Quincy](charts/quincy.svg) · [Revere](charts/revere.svg) · [Saugus](charts/saugus.svg)

## How this works

- `scrape.py` collects each city's offers every morning and adds them to `data/rates.csv`.
- `make_charts.py` rebuilds this README and the charts from that file.
- Basic service is the rate for the period that covers each day.
- The cheapest offer leaves out basic service. Cities are ordered by today's savings.

_This file is generated automatically. Edits made by hand will be overwritten._
