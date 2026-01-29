# 1 Working Team

| Name | GitHub | Role (Sprint 1) |
|------|--------|----------------|
| Paola Vallejo | `@paolavallejo` | Product Owner / Lead Dev |
| Jerónimo Restrepo| `@JeronimoRestrepo48` | Developer |
| Valentina Hidalgo | `@Valehu1208` | Developer |
| Juan Esteban Restrepo | `@Juanes12321` | Developer |
| Samuel Granados | @usuario | Developer |

# 2 Product Vision Board
[FleetPredict](https://miro.com/welcomeonboard/enJ1MVZCUXhkcVp2ZnZrSXVZM0dpbFJZbVZHZU9xN2NnOU5TYzZXVnFXSWhSazdxcnlIcmk0c3haWFd2dnFrMXEwYVgySENnMWYxaG5lVitLYkd5alpBbDVsWEJPK29nNEQ1R2lsVkprbHo1OTdkcE8xWTlXTUl0M3RYSVNVQytBS2NFMDFkcUNFSnM0d3FEN050ekl3PT0hdjE=?share_link_id=991905618675)

# 3 Requirements Prioritisation (MoSCoW)
ID | Functionality / Characteristic | Priority |
|----|-------------------------------|----------|
| FR1 | Role-based access control: users authenticate and are assigned roles (Administrator, Fleet Manager, Mechanic, Driver); access to features depends on role | Must |
| FR2 | Vehicle registry: register and manage fleet vehicles (license plate, VIN, make, model, year, type, status) with CRUD operations and list view | Must |
| FR3 | Monitoring dashboard: single view showing fleet status in near real-time (number of vehicles, status summary, key metrics, recent alerts, upcoming maintenance) | Must |
| FR4 | Maintenance management system: plan, record, and track maintenance tasks (schedule, type, assignee, status). Supports decisions; no automatic scheduling | Must |
| FR5 | Maintenance history per vehicle: view complete history and documentation of past maintenance for each vehicle | Must |
| FR6 | Vehicle health indicators: per-vehicle health indicator (green/yellow/red) to help users prioritize which vehicles need attention | Must |
| FR7 | Alerts and notifications: system sends alerts and notifications (email and/or in-app) so users can act on issues | Must |
| FR8 | Configurable alert thresholds: users can configure when alerts are triggered (thresholds for metrics or due dates) | Should |
| FR9 | Failure prediction engine: engine that produces recommendations (not automatic decisions) on possible failures; users decide actions | Must |
| FR10 | Criticality levels for predictions: predictions are labeled with criticality (low, medium, high, critical) to support prioritization | Should |
| FR11 | Maintenance scheduling support: system suggests maintenance dates/priorities; user confirms or changes. No automatic scheduling | Should |
| FR12 | Analysis and reports: generate standard reports and analyses to support decision-making (maintenance summary, costs, vehicle status) | Should |
| FR13 | Failure trend analysis: analysis of failure trends over time to identify patterns (by vehicle, component, period) | Should |
| FR14 | Cost and savings reports: reports showing costs and estimated savings from preventive actions to justify decisions | Should |
| FR15 | Performance comparison between vehicles: compare performance metrics between vehicles (availability, cost per km) to support decisions | Could |
| FR16 | Data export for external analysis: export data (CSV/Excel) for use in external tools or analysis | Could |