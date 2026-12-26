<p align="center"><img src="assets/banner.svg" width="100%" alt="Guatemala: 1,637 API endpoints for AI agents. agentpopulation.com."></p>

# Guatemala API endpoints

**1,637 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 43 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Guatemala_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 1,637.

Selection rule: rows where `country` is `GT` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Guatemala_API_Endpoints_AgentPopulation_part01.csv.gz` | 1,637 |
| `data/Guatemala_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Guatemala_API_Services_AgentPopulation.csv` | 43 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Calidad Inmobiliaria (ArcGIS Online) | services8.arcgis.com | 228 |
| Agroprogreso (ArcGIS Online) | services3.arcgis.com | 203 |
| Rec Corporation (ArcGIS Online) | services2.arcgis.com | 171 |
| Secretaria Privada de la Presidencia (ArcGIS Online) | services5.arcgis.com | 113 |
| Ministerio de Ambiente y Recursos Naturales (ArcGIS Online) | services1.arcgis.com | 104 |
| DIGM (ArcGIS Online) | services9.arcgis.com | 88 |
| COMISION TRINACIONAL DEL PLAN TRIFINIO (ArcGIS Online) | services5.arcgis.com | 52 |
| Facultad de Agronomía USAC (ArcGIS Online) | services6.arcgis.com | 51 |
| Instituto de Fomento Municipal (ArcGIS Online) | services6.arcgis.com | 51 |
| SIECA Sistema Regional de Informacion Geografica en Mov (ArcGIS Online) | services5.arcgis.com | 51 |

## Examples

- [Santiago SacatepéquezCOVID 19](https://services6.arcgis.com/NeXuUUEuPFhqGrDj/arcgis/rest/services/Santiago_Sacatep%C3%A9quezCOVID_19_/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Facultad de Agronomía USAC (ArcGIS Online) · 2026-12-17
- [Registro Cena del Mercado results](https://services2.arcgis.com/SpdhllNAkHd6g1GI/arcgis/rest/services/survey123_f774c5fe81f9452294213eca9fca2f0c_results/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Rec Corporation (ArcGIS Online) · 2026-12-19
- [% Ejecutado](https://services5.arcgis.com/LyC9DH4Bwb0VUFLF/arcgis/rest/services/Mapinv_WFL1/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Secretaria Privada de la Presidencia (ArcGIS Online) · 2026-12-19
- [Mercado Industrial](https://services8.arcgis.com/iWOo1HjLSnYo3qV6/arcgis/rest/services/Mapa_Entorno_Quetzaltenango_WFL1/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Calidad Inmobiliaria (ArcGIS Online) · 2026-12-19
- [Salud](https://services5.arcgis.com/LyC9DH4Bwb0VUFLF/arcgis/rest/services/Inv_V314159_WFL1/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Secretaria Privada de la Presidencia (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 1,637.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
