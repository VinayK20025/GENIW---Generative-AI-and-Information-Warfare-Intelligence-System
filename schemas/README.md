# Versioned schemas

This directory contains machine-readable contracts used across GENIW.

- `detector-result.schema.json`: one result from one detector execution.
- Future: `incident-record.schema.json`: incident envelope and six independent assessment dimensions.
- Future: evidence acquisition, derivative, review, referral and report schemas.

Do not overwrite historical records when schemas evolve. Increment the schema version, document migrations, and preserve the original record and correction reason.
