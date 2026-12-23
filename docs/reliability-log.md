# Reliability Log

Incidents are recorded in incident-report format: symptoms -> hypothesis -> isolation testing -> root cause -> fix -> prevention.

## 2025 - Intermittent shutdowns under load (PSU failure)

**Symptoms:** Host ran fine at idle but shut off 15-20 minutes into specific games; otherwise stable.

**Hypothesis 1 (GPU/CPU thermal or fault):** Monitored temperatures and fan speeds with a GPU utility; iterated across the game library to isolate which titles triggered shutdowns. No CPU/GPU fault found.

**Research:** Searched for similar cases across builds; no matching pattern.

**History analysis:** Reviewed the machine's history - repeated transit, parts of mixed provenance, and repeated short-circuit events from local storms.

**Hypothesis 2 (PSU):** An aging PSU, stressed by storm transients and transit, was overheating into its built-in protection kill-switch under sustained load.

**Fix:** Replaced the PSU; also found and replaced a second, unrelated failed cooling fan discovered during disassembly. Symptoms resolved immediately; system stable since.

**Prevention:** PSU replaced outright (not re-used); UPS added to the plan to absorb future storm transients.

**Takeaway:** Controlled isolation testing plus environmental history beat guesswork. The same loop applies to user tickets: reproduce -> isolate -> research -> fix -> prevent.
