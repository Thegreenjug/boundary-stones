# Autumn Atlas · Map data and attribution

The game reads the chart and terrain from its local resource pack. No web request, map key or map account is needed to play. The project manifest [sources.json](sources.json) records input locations, file lengths and SHA-256 checksums for this edition. Source servers can change after capture.

## OpenStreetMap

**(c) OpenStreetMap contributors**. Map data is available under the [Open Data Commons Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). See [OpenStreetMap copyright and attribution](https://www.openstreetmap.org/copyright). The [BBBike WashingtonDC regional extract](https://download.bbbike.org/osm/bbbike/WashingtonDC/) supplies the continuous regional network, buildings, parks, water, selected label points, island outlines and tributary traces. The [Geofabrik District of Columbia extract](https://download.geofabrik.de/north-america/us/district-of-columbia.html) supplies additional railway station, library, museum and monument labels. These are offline vector extracts, with no rendered OSM tiles.

The OSM-derived spatial database in this edition is offered under the same ODbL 1.0. Its machine-readable files include the modern batches, hit index, labels, historic water reconstruction and change masks. [FORMAT.md](FORMAT.md) describes how to read the data and recover the bundled vector files. The independent credits below identify other inputs. The license on the database does not change rights in the software, original sound or other independent works.

## Public sources and checks

| Source | Terms and use in this edition |
| --- | --- |
| [USGS National Hydrography Dataset areas](https://hydro.nationalmap.gov/arcgis/rest/services/nhd/MapServer/9) and [3D Elevation Program](https://www.usgs.gov/3d-elevation-program) | US federal public-domain data. See [USGS copyright and credit guidance](https://www.usgs.gov/information-policies-and-instructions/copyrights-and-credits). NHD river areas bridge gaps in the extract. Nine 3DEP terrain tiles supply modern relief. Heights were resampled, smoothed and altered for reconstructed tidal land. USGS has not approved the reconstruction. |
| [District of Columbia GIS boundary-stone survey](https://maps2.dcgis.dc.gov/dcgis/rest/services/DCGIS_DATA/Property_and_Land_WebMercator/FeatureServer/42) | District of Columbia Office of the Chief Technology Officer, DC GIS. Washington DC Historic Boundary Stones. The [dataset record](https://maps2.dcgis.dc.gov/arcgis/rest/services/DCGIS_DATA/Property_and_Land/MapServer/42/iteminfo) specifies [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes include projection of 39 location records, shortened descriptions and added notes on status, movement and replacements. No District branding or endorsement. |
| [Arlington County GIS](https://gisdata-arlgis.opendata.arcgis.com/) and [City of Alexandria GIS](https://www.alexandriava.gov/gis/open-data) | [Arlington park polygons](https://arlgis.arlingtonva.us/arcgis/rest/services/Open_Data/od_Park_Polygons/FeatureServer/0) and [Alexandria parks](https://permittinggispublic2.alexandriava.gov/server/rest/services/alxEnergovBaseMap/MapServer/24) were used for name and position checks. Both agencies publish open data. Alexandria provides it as is. No blanket license for redistribution of all local GIS content was assumed. The shipped park geometry and label text come from OSM. |
| [Library of Congress, Andrew Ellicott, Territory of Columbia](https://www.loc.gov/item/88694130/) and [DC GIS, Washington in 1792](https://maps2.dcgis.dc.gov/arcgis/rest/services/DCGIS_HISTORICAL/View_DC_WebMercator/MapServer) | Historical cartographic references. The Ellicott manuscript is a public-domain historical work. Both images were consulted to interpret bends, points, tributaries and islands. Only newly drawn geometry is included. Neither reference raster is distributed. |
| [Boundary Stones of Washington, D.C.](https://boundarystones.org/) | Site histories and the additional SE4 coordinate were consulted as factual references. The committee's photos, map artwork and articles are excluded. Modern locations refer to the available inventories and do not establish ownership, access or the position of the original monument. |
| [Geography decisions](GEOGRAPHY.md) | NPS, Alexandria archaeology, USGS place names, local historical scholarship and later public records were consulted for historical interpretation. Original summaries only. |

This is a game map. Field conditions may differ, and some survey markers stand on private or restricted land.

## Line and Tide · 20 December 2026

The 66 town junctions are derived from [US Census TIGER/Line roads](https://www2.census.gov/geo/tiger/TIGER2023/ROADS/), supplied in the project’s Alexandria street table. Federal public-domain reference data. Reprojected to the game grid. The association of current axes with period streets is interpretive. The earlier bank marker refers to the [1749 town plan](https://www.loc.gov/item/98687108/). The [1798 plan](https://www.loc.gov/item/91681006/) informs the surrounding blocks. No plan imagery is included.

The sight line uses the DC boundary survey and derived corner-line ticks in the project control table. The DC GIS attribution and CC BY 4.0 terms above apply to those inputs. Interior ticks, sampled slopes and the approximate 302-pole mark were calculated for this game. USGS 3DEP supplies the underlying modern relief. Local property references also use [National Register point data](https://mapservices.nps.gov/arcgis/rest/services/cultural_resources/nrhp_locations/MapServer) from the National Park Service. Locations and buildings were interpreted and edited.

The tide exercise uses the modern Washington mean range from [NOAA station 8594900](https://tidesandcurrents.noaa.gov/datums.html?id=8594900). Federal public-domain datum. The clock, curve, positions, depths, holds and cargo problem are original simulations. No historical water levels or navigational predictions are distributed. No agency endorses the game.

## The Old Roads · private playtest · 21 December 2026

The nearest-street strip reads the existing offline OpenStreetMap data, © OpenStreetMap contributors, ODbL 1.0. The database and terms described above remain with the player. DC GIS boundary coordinates and control-derived intervals retain the attribution and CC BY 4.0 terms above. The historical road interpretation uses the [Library of Congress sheet](https://www.loc.gov/item/88694130/), historical records and the street alignment references above. The local terrain grid has the same provenance as before.

The four lists of names refer to court orders transcribed in [Fairfax County Road Orders 1749–1800](https://rosap.ntl.bts.gov/view/dot/19605/dot_19605_DS1.pdf), Beth Mitchell, Virginia Transportation Research Council. Transcription © 2003 Commonwealth of Virginia. [Stuart’s letter](https://www.loc.gov/item/mgw437250/) informs the market. [Memorializing the Enslaved in Arlington](https://enslavedarl.org/) informs several notes. Source identifiers accompany the game data. No general redistribution permission is assumed for third-party research or transcription, so the public edition leaves those four lists out. Community review of the history remains open. No external reader endorsement is claimed.

## Recordings, prints, movement and pictures · 29 December 2026

| In the game | Source and terms |
| --- | --- |
| Wolves, geese, crickets, fox, thunder, rain, hens, killdeer, osprey and musket shots | Recordings courtesy of the [National Park Service](https://www.nps.gov/yell/learn/photosmultimedia/soundlibrary.htm), stated by the park service to be in the public domain. Wolves recorded by Jennifer Jerrett, NPS and MSU Acoustic Atlas. One killdeer recording by Peter Comley. Cut and edited for the game. **Settings & credits**, then **Recordings**, lists each one. No agency endorses the game. |
| The fiddle at Suter’s inn | Solo violin samples from [VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE), Versilian Studios, CC0 1.0. |
| Some walking and working movements | Adapted from [Mesh2Motion](https://github.com/Mesh2Motion/mesh2motion-app) and Quaternius, CC0 1.0. |
| Six animal prints in the nature pages | Mark Catesby. Eagle and catfish from the National Gallery of Art, CC0. Jay, pigeon, buzzard and goose from the Smithsonian Libraries copy, marked not in copyright. Cropped and turned. |
| The painted pictures in the opening | Made for this game with OpenAI image generation. They are imagined scenes, not historical pictures. |
| Other drawings, models, sounds and the reading voice | Made for this game with its own code. |
