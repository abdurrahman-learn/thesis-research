# Image Data

Use licensed, appropriately consented retinal fundus photographs with documented camera, image quality, grading protocol, and label provenance. Keep protected clinical images in approved storage rather than committing them to Git.

Link each image to the tabular record through a pseudonymous `sample_id`. Do not place names, medical-record numbers, or other direct identifiers in paths or manifests.

# Tabular Data

`raw-data.csv` preserves authorized source features; `processed-data.csv` contains documented, reproducible transformations. Candidate inputs include age band, diabetes duration, screening history, and other clinician-approved features. Use pseudonymous `sample_id` to pair records with fundus images; exclude direct identifiers and restrict access to sensitive variables.
