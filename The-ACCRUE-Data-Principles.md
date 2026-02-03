# The ACCRUE Data Principles

These principles carry equal weight. They are ordered solely to form the acronym. These principles form the minimal requirements for a dataset to be maintainable, usable, and valuable. Violating any one of them risks all three.

## A — Atomicity. 

Data must be as granular as possible. Never store only aggregated data; aggregate on demand, not at rest.

## C — Connectability. 

Data must be joinable with other datasets. A unique ID is the minimum — but a schema designed in isolation that cannot connect to anything else is a dead dataset.

## C — Compatibility. 

Schemas will evolve. When they do — typically by adding new fields — the change must be safe in both directions. 

* Backward compatibility: new readers must be able to read old data without issue; old data must remain meaningful and valid after the schema changes. 
* Forward compatibility: old readers must be able to read new data without breaking; new fields should be optional with sensible defaults, and unknown fields should be gracefully ignored. 

Design every schema change as if both old and new readers will encounter both old and new data. This should be the contract for any long-lived schema.

## R — Raw. 

Always preserve the original raw data, unaltered and read-only. Every downstream dataset is derived; the raw source is sacred.

## U — Uniqueness. 

Every record must have a unique identifier. Without it, deduplication, tracking, and joining become guesswork.

## E — Explicitness. 

Data must be unambiguous at every level. 

* Type is explicit: Every field must be strongly typed and enforce its type at ingestion.
* Definition is explicit: Every field must be well-defined with a clear purpose.
* Missingness is explicit: Missing values must be explicit (e.g., NULL, not silently coded as 0 or empty string) — missingness is itself signal.

