# Image Data

Use licensed SAR and/or optical satellite image sequences with documented sensor, acquisition time, spatial resolution, preprocessing, and cloud/quality flags. Keep large source scenes in approved storage rather than committing them to Git.

Pair imagery to hydrometeorological records with `tile_event_id` and documented spatial-temporal alignment.

# Tabular Data

`raw-data.csv` preserves authorized gauge and contextual records; `processed-data.csv` contains reproducible transformations. Candidate fields include rainfall, river level, elevation, land cover, and exposure estimates. Use `tile_event_id` to link a record to image patches and document all spatial-temporal joins.
