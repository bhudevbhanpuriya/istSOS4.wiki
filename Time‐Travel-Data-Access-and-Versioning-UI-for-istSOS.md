**Medium size project – duration 175 hrs**  
**Mentors:** Massimiliano Cannata, Daniele Strigaro, Claudio Primerano  

---

## Project Summary

This project focuses on building a graphical **Time-Travel and Versioning UI** for the istSOS web administration interface.

Currently, istSOS already provides strong backend support for time-travel and versioning through dedicated models, version-aware schemas, and API parameters like `as_of` and `from_to`. However, these capabilities are not exposed in the web UI, requiring users to manually construct API queries.

To address this, the project will deliver a user-friendly interface that:

- Allows users to select a specific timestamp or time range  
- Displays historical states of entities directly in the UI  
- Provides a commit history viewer to track how data evolves over time  
- Eliminates the need for manual API interaction  

This will make istSOS significantly more accessible, especially for non-technical users.

---

## Benefits to the Community

**Ease of Use:**  
Provides a simple graphical interface for accessing historical data without writing API queries.

**Improved Transparency:**  
Users can clearly see how data changes over time through commit history and version tracking.

**Reproducibility:**  
Researchers can retrieve exact historical states, improving scientific reliability.

**Better Data Governance:**  
Administrators gain visibility into who changed what and when.

---

## Technology Stack

`Python`  
`JavaScript`  
`React`  
`Node.js`  
`PostgreSQL`  
`REST API`  
`Docker`  

---

## Project Schedule

_All times are in Asia/Kolkata timezone._

| Phase | Duration | Description |
|------|--------|------------|
| Community Bonding | May 1 – May 24 | Study backend models, API endpoints, and finalize UI design |
| Coding Phase 1 | May 25 – June 21 | Build time selection UI and query mapping layer |
| Coding Phase 1 (cont.) | June 22 – July 6 | Extend historical views and integrate entities |
| Midterm Evaluation | - | Working prototype with core functionality |
| Coding Phase 2 | July 7 – July 26 | Implement commit history viewer and comparison views |
| Coding Phase 2 (cont.) | July 27 – August 15 | Testing, bug fixing, backend gap handling |
| Final Phase | August 17 – August 24 | Documentation, cleanup, final submission |

---

## Deliverables

- Time-selection UI (instant + range)  
- Query mapping layer for API parameters  
- Historical entity viewer  
- Commit history and timeline viewer  
- Backend support fixes (if required)  
- Tests and documentation  

---

## Notes

- The UI will follow a **thin frontend / thick backend** approach  
- Existing backend functionality will remain unchanged  
- New features will be **additive**, not disruptive  