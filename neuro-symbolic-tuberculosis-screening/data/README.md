# Image Data

Use authorized, de-identified chest X-rays with documented provenance, projection, image quality, and label protocol. Keep protected clinical images in approved storage rather than committing them to Git.

Pair images and clinical tables only through a pseudonymous `sample_id`. Do not store patient identifiers in filenames or manifests.

# Tabular Data

`raw-data.csv` preserves authorized source features; `processed-data.csv` contains reproducible transformations. Candidate fields include coded symptoms, exposure history, and clinician-approved risk factors. Pair with chest X-rays using pseudonymous `sample_id`; keep clinical rules separately versioned and clinician-reviewed.
