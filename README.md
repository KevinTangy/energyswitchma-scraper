# Electricity Rate Tracker

Daily electricity supply rates from [EnergySwitch MA](https://energyswitchma.gov), comparing each city's utility basic service rate (National Grid or Eversource) with the cheapest supplier offer.

**Last updated:** December 29, 2026

## Today's savings

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/savings-dark.svg">
  <img src="charts/savings.svg" alt="Bar chart: how many cents per kWh less the cheapest supplier offer costs than the utility's basic service in each city today">
</picture>

| City | Utility | Basic service | Cheapest offer | Cheapest supplier | Savings | Cheapest non-town-program offer | Supplier | Savings |
|---|---|---:|---:|---|---:|---:|---|---:|
| Winthrop | National Grid | 17.185¢ | 12.910¢ | Town of Winthrop Community Electricity | 4.275¢ | 13.370¢ | Town Square Energy | 3.815¢ |
| Winchester | Eversource | 17.323¢ | 13.120¢ | Town of Winchester: WinPower | 4.203¢ | 13.470¢ | Town Square Energy | 3.853¢ |
| Waltham | Eversource | 17.323¢ | 13.200¢ | Town of Waltham Community Electricity | 4.123¢ | 13.470¢ | Town Square Energy | 3.853¢ |
| Somerville | Eversource | 17.323¢ | 13.220¢ | City of Somerville Community Choice Electricity | 4.103¢ | 13.470¢ | Town Square Energy | 3.853¢ |
| Stoneham | Eversource | 17.323¢ | 13.360¢ | Town of Stoneham Community Electricity Aggregation | 3.963¢ | 13.470¢ | Town Square Energy | 3.853¢ |
| Arlington | Eversource | 17.323¢ | 13.380¢ | Town of Arlington Community Electricity | 3.943¢ | 13.470¢ | Town Square Energy | 3.853¢ |
| Brookline | Eversource | 17.323¢ | 13.400¢ | Town of Brookline Green Electricity | 3.923¢ | 13.470¢ | Town Square Energy | 3.853¢ |
| Boston | Eversource | 17.323¢ | 13.470¢ | Town Square Energy | 3.853¢ | 13.470¢ | Town Square Energy | 3.853¢ |
| Burlington | Eversource | 17.323¢ | 13.470¢ | Town Square Energy | 3.853¢ | 13.470¢ | Town Square Energy | 3.853¢ |
| Cambridge | Eversource | 17.323¢ | 13.470¢ | Town Square Energy | 3.853¢ | 13.470¢ | Town Square Energy | 3.853¢ |
| Chelsea | Eversource | 17.323¢ | 13.470¢ | Town Square Energy | 3.853¢ | 13.470¢ | Town Square Energy | 3.853¢ |
| Woburn | Eversource | 17.323¢ | 13.470¢ | Town Square Energy | 3.853¢ | 13.470¢ | Town Square Energy | 3.853¢ |
| Malden | National Grid | 17.185¢ | 13.345¢ | Malden Community Electricity | 3.840¢ | 13.370¢ | Town Square Energy | 3.815¢ |
| Everett | National Grid | 17.185¢ | 13.370¢ | Town Square Energy | 3.815¢ | 13.370¢ | Town Square Energy | 3.815¢ |
| Medford | National Grid | 17.185¢ | 13.370¢ | Town Square Energy | 3.815¢ | 13.370¢ | Town Square Energy | 3.815¢ |
| Melrose | National Grid | 17.185¢ | 13.370¢ | Town Square Energy | 3.815¢ | 13.370¢ | Town Square Energy | 3.815¢ |
| Quincy | National Grid | 17.185¢ | 13.370¢ | Town Square Energy | 3.815¢ | 13.370¢ | Town Square Energy | 3.815¢ |
| Revere | National Grid | 17.185¢ | 13.370¢ | Town Square Energy | 3.815¢ | 13.370¢ | Town Square Energy | 3.815¢ |
| Saugus | National Grid | 17.185¢ | 13.370¢ | Town Square Energy | 3.815¢ | 13.370¢ | Town Square Energy | 3.815¢ |

Rates are in cents per kWh. Savings is basic service minus the offer; a negative number would mean basic service is cheaper. The non-town-program columns leave out the town's own electricity program (municipal aggregation), showing the best deal from a regular supplier.

## Rate history

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/all-cities-dark.svg">
  <img src="charts/all-cities.svg" alt="Small charts, one per city, of the utility basic service rate and the cheapest supplier rate over time">
</picture>

Larger chart for one city: [Winthrop](charts/winthrop.svg) · [Winchester](charts/winchester.svg) · [Waltham](charts/waltham.svg) · [Somerville](charts/somerville.svg) · [Stoneham](charts/stoneham.svg) · [Arlington](charts/arlington.svg) · [Brookline](charts/brookline.svg) · [Boston](charts/boston.svg) · [Burlington](charts/burlington.svg) · [Cambridge](charts/cambridge.svg) · [Chelsea](charts/chelsea.svg) · [Woburn](charts/woburn.svg) · [Malden](charts/malden.svg) · [Everett](charts/everett.svg) · [Medford](charts/medford.svg) · [Melrose](charts/melrose.svg) · [Quincy](charts/quincy.svg) · [Revere](charts/revere.svg) · [Saugus](charts/saugus.svg)

## How this works

- `scrape.py` collects each city's offers every morning and adds them to `data/rates.csv`.
- `make_charts.py` rebuilds this README and the charts from that file.
- Basic service is the rate for the period that covers each day.
- The cheapest offer leaves out basic service. Cities are ordered by today's savings.

_This file is generated automatically. Edits made by hand will be overwritten._
