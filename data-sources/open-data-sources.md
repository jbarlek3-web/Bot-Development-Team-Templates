# Open Data Sources

Free, public sources a land development bot team can use for screening and coordination. No paid data service is required to run these templates, and no source below supplies a pricing formula, a buy box, or a company procedure. Insert your own criteria where the templates ask for them.

## Rules for every source

1. Run the jurisdiction gate first. See `../docs/jurisdiction-gate.md`. Do not pull project data for a project that has not passed the gate.
2. Record the source name, the exact record or layer, the URL or service endpoint, the vintage or effective date, and the date retrieved, on every fact taken from a source.
3. Open data is screening data. It is not a survey, a title opinion, a wetland delineation, a geotechnical report, or an engineering determination. Licensed professionals make those calls.
4. Check the terms of the source before redistributing anything derived from it. Attribution and share-alike duties travel with the data.
5. When two sources disagree, keep both, name both, and escalate. Do not silently pick the convenient one.
6. A missing layer means the data was not found in that source. It never proves the feature does not exist on the ground.

## Parcels, zoning, permits, and local records

The authoritative record for a parcel is local. There is no single national parcel or zoning database in this pack, by design: coverage, accuracy, and terms vary by county and municipality.

- **County GIS / assessor / tax office** — parcel boundaries, parcel identifiers, ownership of record, assessed values, land use codes, and sale history where published. Find the official county portal, record the exact layer name and update date, and treat the boundary as a tax-map boundary, not a survey.
- **Municipal and county planning departments** — zoning maps and ordinances, subdivision and land development ordinances, comprehensive plans, future land use maps, overlay districts, and application checklists. Always work from the adopted ordinance text and its amendment date, not a summary page.
- **Permit and inspection portals** — issued permits, inspection results, and certificates where the jurisdiction publishes them. Many jurisdictions publish these through open data portals; record the dataset name and refresh cadence.
- **Clerk, recorder, and register of deeds** — deeds, plats, easements, covenants, and liens, where the jurisdiction provides public search. Access and fees vary; follow the office's published terms.
- **Meeting agendas and minutes** — planning commission, zoning board, and governing body records. Use them to verify hearing dates, conditions of approval, and ordinance amendments.
- **State transportation department** — traffic counts, functional classification, planned projects, and driveway or encroachment permit requirements for state routes.
- **State environmental and natural resource agencies** — published permit records, water quality and stormwater program pages, and state-listed species or habitat data where the agency publishes it for planning use.
- **Utility providers and authorities** — published service area maps, capacity and connection policies, and tap or connection fee schedules. A service area map is not a capacity commitment; get capacity in writing from the provider.

Discovery method for any new market: start from the official county and municipal websites, follow their GIS and open data links, and log each portal in the project record with its terms before first use. Do not scrape a portal whose terms prohibit it, and do not use a login you were not given.

## Federal and national open data

### Flood hazard — FEMA
- National Flood Hazard Layer services and Flood Map Service Center products: https://hazards.fema.gov/femaportal/resources/flood_map_svc.htm
- Effective NFHL ArcGIS REST service: https://hazards.fema.gov/arcgis/rest/services/public/NFHL/MapServer
- Use for: flood zones, floodways, base flood elevations where mapped, panel numbers, and letters of map change.
- Limits: distinguish effective, preliminary, and pending data. A point check is not a parcel determination. Elevation certificates and survey data govern where they exist.

### Elevation and hydrography — USGS
- The National Map data delivery: https://www.usgs.gov/the-national-map-data-delivery/gis-data-download
- National Map Downloader: https://apps.nationalmap.gov/downloader/
- Use for: 3D Elevation Program DEMs and lidar availability, contours, hydrography, boundaries, structures, and transportation layers.
- Limits: record DEM resolution and vintage. Screening topography never replaces a boundary and topographic survey.

### Soils — USDA Natural Resources Conservation Service
- Getting started with Web Soil Survey: https://www.nrcs.usda.gov/conservation-basics/soil/getting-started-with-web-soil-survey
- Soil Data Access services: https://sdmdataaccess.sc.egov.usda.gov/
- Use for: SSURGO soil map units, hydrologic soil groups, drainage class, depth to water table and bedrock, and suitability ratings.
- Limits: soil survey mapping is not a site-specific geotechnical investigation, and suitability ratings do not approve a septic system, a foundation, or a stormwater design.

### Wetlands — U.S. Fish and Wildlife Service
- National Wetlands Inventory wetlands data: https://www.fws.gov/program/national-wetlands-inventory/wetlands-data
- Use for: mapped wetland and deepwater habitat extent and type, as a screening layer.
- Limits: NWI mapping is not a jurisdictional delineation. Absence of a mapped wetland does not prove absence on the ground. Delineation and permitting decisions belong to qualified professionals and the permitting agencies.

### Demographics, housing, and boundaries — U.S. Census Bureau
- Census developer resources and Data API: https://www.census.gov/developers/
- TIGERweb REST services: https://tigerweb.geo.census.gov/tigerwebmain/TIGERweb_restmapservice.html
- Census Geocoder: https://geocoding.geo.census.gov/geocoder/
- Use for: American Community Survey demographics, income, housing, and commuting data; tract, block group, place, and county boundaries; address geocoding to census geography.
- Limits: record the ACS vintage and whether the estimate is 1-year or 5-year. Margins of error are part of the fact, not a footnote to drop.

### Rents and housing programs — HUD
- Fair Market Rents dataset: https://catalog.data.gov/dataset/fair-market-rents
- Fair Market Rents documentation: https://www.huduser.gov/portal/datasets/fmr.html
- Use for: Fair Market Rent and Small Area Fair Market Rent screening where a rental component is being evaluated.
- Limits: FMRs are program benchmarks, not market rent evidence for a specific project. Record the fiscal year.

### Environmental facilities and compliance — EPA
- Envirofacts datasets and API: https://www.epa.gov/enviro/download-additional-envirofacts-datasets
- Envirofacts data service API: https://www.epa.gov/enviro/envirofacts-data-service-api
- Use for: regulated facility locations, permit and compliance records, cleanup program listings, and drinking water system records, as screening inputs for environmental due diligence.
- Limits: a database listing is a flag for the environmental professional, not a finding. A clean database search is not a Phase I Environmental Site Assessment.

### Precipitation — NOAA
- Precipitation Frequency Data Server: https://hdsc.nws.noaa.gov/hdsc/pfds/pfds_map_cont.html
- Use for: Atlas 14 point precipitation frequency estimates by duration and recurrence interval, with confidence intervals, as an input the design engineer verifies.
- Limits: record the Atlas volume, version, and whether the estimate is partial-duration or annual-maximum series. The governing ordinance may require a specific storm, method, or climate adjustment.

### Broadband availability — FCC
- National Broadband Map: https://broadbandmap.fcc.gov/about
- Use for: provider-reported fixed and mobile broadband availability screening.
- Limits: availability is provider-reported. Confirm serviceability and construction requirements with the provider before promising connectivity.

### Base map and local features — OpenStreetMap
- Copyright and license: https://www.openstreetmap.org/copyright
- Use for: roads, paths, buildings, land use, and points of interest as a reference layer.
- Limits: OpenStreetMap data is licensed under the Open Database License. Credit OpenStreetMap and its contributors, and meet the share-alike duty for derivative databases. Completeness varies; verify anything decision-critical against an official record.

## Source log entry

```text
Fact: [What was taken from the source]
Source: [Publisher and dataset or layer name]
Record: [Exact record, layer, panel, or table identifier]
URL or endpoint: [Exact address used]
Vintage / effective date: [Date]
Retrieved: [YYYY-MM-DD]
Terms checked: [Yes, with attribution or limits noted]
Used by: [Agent role]
```
