# Map data

The map uses Oregon Department of Education 2026–27 First Period Periodic Attendance district-level records and U.S. Census Bureau 2026 TIGER/Line boundary shapefiles for Oregon (unified, elementary and secondary school districts).

The binary segments concatenate to a gzip-compressed GeoJSON FeatureCollection, with 197 geographic school district polygons, of which 196 have a corresponding ODE reporting-district row. The data preserve all published suppression flags and bounded rates. The map displays suppressed and unavailable values as N/A, with an explanatory methodology note.

The crosswalk documents the district names and identifiers, 176 direct normalised name matches, 20 reviewed name variants, and the three unmatched/excluded records. ODE YCEP has no geographic district polygon; McDermitt has no attendance row; the Census undefined school district placeholder is not displayed. Harney County Union High SD 1J overlaps elementary district geography and is separately selectable.

To reconstruct the source GeoJSON: concatenate districts-00.bin through districts-07.bin in order and decompress as gzip. SHA-256 of the uncompressed GeoJSON: 03a7bda1928bfb4fb1349b8d747e6a27b77b6c0970eba04449a1d915d423bec8
