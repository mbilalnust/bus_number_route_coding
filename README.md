# Bus route coding

Per-route processing of Sejong bus data, one script per route number,
building the stop sequences and timetable structure later analyses read.

KAIST research project.

## What is here
- `bus_data.R`, `bus_data_try.R` — loading and shaping the raw data.
- `bus_1000.R` .. `bus_1005.R`, `bus_990_imp.R` — per-route processing.

The per-route split is deliberate: each route had its own irregularities in
stop ordering and naming, and handling them separately was more tractable
than one branching script.
