# Trip handoff prototype

**Live demo:** https://aashravshah.github.io/concur-trip-prototype/

An interactive prototype built for an SAP Concur product teardown. It follows one synthetic business week (Bengaluru → Mumbai → Pune, 14–18 Dec) and compares two ways of turning bookings, card charges and receipts into trip reports:

- **Illustrative date-based baseline**: groups expenses by trip dates, modelled on By Trip.
- **Proposed contextual reconciliation**: scores each expense against shared trip context (date, city, category) and decides to **link, ask, or wait** for late data.

Move the time slider to watch 18 input records arrive, answer the questions the proposed approach asks, and try the six edge cases.

**Honest label:** all data is synthetic. It shows how the logic works, not real-world accuracy. The SAP Concur Expense Automation Agent is not modelled. Thresholds and tie-breaks are assumptions you can change with the sliders.

One self-contained HTML file with no build step and no data collection.
