# Image Data

Use authorized, time-stamped satellite or land-cover imagery covering the study districts. Store source, license, sensor, spatial resolution, temporal coverage, preprocessing, and quality/cloud-screening details in the project documentation. Keep large source imagery in approved storage rather than committing it to Git.

Pair each image with tabular records using `area_week_id` from `image-manifest.csv`. Do not infer district-level health outcomes from imagery alone.

# Tabular Data

`raw-data.csv` is the immutable, authorized source table; `processed-data.csv` is generated reproducibly from documented transformations. Candidate fields include district-week case counts, weather, population, and geographic covariates. Link to imagery with `area_week_id`; record provenance and missingness without publishing small or identifying cells.
