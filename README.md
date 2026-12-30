<p align="center"><img src="assets/banner.svg" width="100%" alt="COVID-19: 5,711 API endpoints for AI agents. agentpopulation.com."></p>

# COVID-19 API endpoints

**5,711 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 716 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/COVID_19_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 5,711.

Selection rule: rows whose title contains one of these words: `covid, covid19, coronavirus`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/COVID_19_API_Endpoints_AgentPopulation_part01.csv.gz` | 5,711 |
| `data/COVID_19_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/COVID_19_API_Services_AgentPopulation.csv` | 716 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| data.cdc.gov | data.cdc.gov | 632 |
| statutoryinstruments-api.parliament.uk | statutoryinstruments-api.parliament.uk | 435 |
| INFORMATICA (ArcGIS Online) | services7.arcgis.com | 306 |
| data.ct.gov | data.ct.gov | 275 |
| opendata.maryland.gov | opendata.maryland.gov | 222 |
| data.cityofnewyork.us | data.cityofnewyork.us | 134 |
| bcmaps.bradfordco.org | bcmaps.bradfordco.org | 118 |
| analisi.transparenciacatalunya.cat | analisi.transparenciacatalunya.cat | 102 |
| ArcGIS organization 0MSEUqKaxRlEPj5g | services1.arcgis.com | 95 |
| data.cityofchicago.org | data.cityofchicago.org | 94 |

## Examples

- [COVID-19 Spending](https://controllerdata.lacity.org/resource/3sn9-wkuu.json?$limit=5) · controllerdata.lacity.org · 2026-12-16
- [Donations received by covid-19](https://datosabiertos.navarra.es/datastore/dump/efef5ae9-d171-47ab-b878-84f814b9bf95?format=xml&bom=True) · datosabiertos.navarra.es · 2026-12-16
- [COVID-19 (Open Source) Mortality Rate Unclassed Colours](https://services5.arcgis.com/XqaKEQIgV03geG0E/arcgis/rest/services/COVID19_Exploring_Data_Classification_V2_WFL1/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · MOE-EduGIS (ArcGIS Online) · 2026-12-17
- [Covid Cases Confirmed](https://services.arcgis.com/iPiPjILCMYxPZWTc/arcgis/rest/services/Covid19_Final/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · County of Peoria (ArcGIS Online) · 2026-12-19
- [COVID Zip Code Data (Public)](https://services.arcgis.com/sbDzK061dd6DNPHv/arcgis/rest/services/survey123_7ef400ab067740ec99ecda425adde52c_stakeholder/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · City of Independence (ArcGIS Online) · 2026-12-23

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 4,833, xml 446, csv 384, geojson 48.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
