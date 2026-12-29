# Autumn Atlas · Offline data guide

The player loads the same local vectors used by the editable project. The data files are available in the portable ZIP under **data/vectors** and in the project under **atlas/data**. The separate source GeoJSON and edit files are in **data**. These are unencrypted machine-readable files. The [notice](LICENSES.md) explains reuse.

## Coordinates

GeoJSON positions use longitude then latitude in decimal degrees. Project through EPSG 26918. Every internal 2D point is a pair of metres, east minus 322000 and 4298000 minus north. All binary values are little endian.

- **hydro_1791.geojson** contains the period water and landform catalogue. A creek line names a channel. Its wetted width is already part of a water polygon. Shoals and marsh are overprinted surface classes. A shoreline is an annotated trace. Draw the exterior and holes of the union of the water polygons for the final wet edge.
- **shore_changes.geojson** records restored and removed water against the modern baseline. For the precise tinted area displayed in the game, use layer 18.
- **places_1791.geojson** contains historical or constructed travel anchors. The name is the stable place ID. **stones.geojson** contains modern marker coordinates, survival information, survey side year and circuit order beginning at Jones Point.
- **controls.json** rows contain name, reference longitude, latitude, projected x, projected z, comparison x, comparison z, separation in metres and method.
- **atlas.json** is the runtime index of register entries, control points, stone records and place coordinates. The last two numbers in a register or stone row are the projected coordinates.
- **terrain.bin** contains 1,801 × 1,751 float32 elevations at 20 m intervals. Origin is x = −20000, z = −22000. Rows run eastward, then southward. **cover.bin** uses the same layout with one byte per sample. Codes 0 through 5 mean rural, town, marsh, flat, shore and upland watercourse.
- **modern.bin** and **historical.bin** contain a sequence of mesh records. Read two unsigned 32-bit integers for layer and triangle flag, four float32 bounds in min x, min z, max x, max z order, then a 32-bit unsigned payload byte length. The payload is a flat sequence of float32 coordinate pairs. Every two vertices form one independent segment if the flag is zero. Otherwise each group of three is a triangle.
- **cells.json** maps a string of two kilometre indices separated by a slash to byte offset and length in **features.bin**. Floor projected x and z each divided by 1000. Each UTF-8 JSON array there lists the layer, name and flat coordinate sequence of each hit candidate. A feature may occur in more than one cell. **labels.json** stores priority, name, x and z.

| Layers | Meaning |
| --- | --- |
| 0–5 | Period water, flats, marsh, channel, broken edge, solid edge |
| 6–9 | Local marsh strokes and flat dots, then their regional versions |
| 10–13 | Modern parks, building outlines, water and shoreline |
| 14–17 | Rail, local roads, major roads and bridges |
| 18 | Estimated water or marsh changed to land, stored in historical.bin and drawn with the comparison |

## Line and Tide

**field.json** uses the same projected coordinates. Each crossing key combines two street names. Water is the period label on the alignment called Lee today. The ends array lists the south corner followed by three proportional marks on the long South–West side. These are separate from the modern objects in atlas.json. The casts array holds the south shelf, outer reach and channel. The game reads bed height at each station from terrain.bin.

A player can export a CSV from the observations page. Each row is a model cast. Time is local to the exercise. The elapsed_min column counts simulated minutes from midnight on its first day. UTM columns give easting and northing in metres in EPSG 26918. Depths are positive downward in feet. The tide is signed relative to the game’s baseline. Subtract it from the half-foot reading to estimate mean-level depth. The additional decimal places describe the model calculation. They do not improve the precision of the observation.

## The Old Roads · 21 December 2026

The build order is line_data.py, local_data.py, research_check.py. All three run offline. Coordinates use the local UTM grid above.

- **field.json** keeps the 66 crossings and three casts. The fourteen entries in ends run from SOUTH through SW1–SW9, WEST and NW1–NW3. Each span is divided into 160 model chains. The matching settings array counts from the preceding nominal tick. Three entries use 151, 152 and 167 chains. The NW3 setting extends beyond the tick. Profiles blend the existing ridge grade into the terrain grid as in the game.
- **local.json** contains five roads, the church_turn index into the ferry road, ford centres and radii, direction posts with arm targets, and crop rectangles. Each field contains ID, x, z, width, depth, turn in degrees and crop.
- The places list adds nine stops. The changes list revises existing IDs. Notes contain a page, evidence rating, position and radius in metres. An optional stage delays display. Road lists contain order dates, names and limits. Purse amounts use whole pence. The stones dictionary is keyed by the forty atlas IDs.
- **Book compatibility.** Optional road data stores met IDs, indexes along each list and pence. Observations adds proof in quarter inches and score rows of interval number, projected length error in feet and lateral drift in feet. Old journal headings supply earlier completion evidence. A missing road section starts at 144d. The edition uses the established v1 filenames. Keep the data with this build.

## The river south · 24 December 2026

- **terrain.bin** and **cover.bin** have 250 more rows, from z = 8020 to z = 13000. The first 1,501 rows are the same bytes as before.
- **south.bin** changes posts for display, as upland.bin does. It holds two int32 counts, then rows of int32 index and float32 elevation, then rows of int32 index and float32 cover code. It deepens the river bed beside the old edge and replaces the old last row, z = 8000. The project's extend_south.py writes it.
- **south.json** holds the road from Cameron to Mount Vernon's west gate, its evidence label, its source and one ford with a radius in metres.
- The modern layers still end at z = 8000.
