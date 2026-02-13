# 1 Working Team

| Name | GitHub | Role (Sprint 1) |
|------|--------|----------------|
| Paola Vallejo | `@paolavallejo` | Product Owner / Lead Dev |
| Jerónimo Restrepo| `@JeronimoRestrepo48` | Developer |
| Valentina Hidalgo | `@Valehu1208` | Developer |
| Juan Esteban Restrepo | `@Juanes12321` | Developer |
| Samuel Granados | `@samuelg55454` | Developer |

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
| FR17 | Intelligent route optimizer (suggestions): tool that suggests routes/alternatives based on vehicle condition and constraints; user chooses the route | Could |
| FR18 | Sensor data integration: ingest and visualize sensor data (temperature, vibration, pressure) for vehicles | Could |
| FR19 | GPS and driving data integration: ingest and use GPS and driving data to provide context for predictions and reports | Could |
| FR20 | Spare parts and inventory management: manage spare parts and inventory (stock, usage) to support maintenance planning | Could |
| FR21 | User profile management: users can view and update their profile information (name, email, phone, preferences, notification settings) | Must |
| FR22 | Vehicle type and category management: define and manage vehicle types/categories with specific maintenance intervals and requirements | Should |
| FR23 | Maintenance templates: create reusable maintenance templates for common maintenance tasks to speed up task creation | Should |
| FR24 | Work order management: generate and track work orders for maintenance tasks with status, assignee, and completion tracking | Should |
| FR25 | Regulatory compliance tracking: track and manage regulatory compliance requirements (inspections, certifications, licenses) with expiration alerts | Should |
| FR26 | Supplier management: manage supplier information (name, contact, parts supplied, pricing) to support procurement decisions | Could |
| FR27 | Audit log: system records all user actions and system events for audit and security purposes (who did what, when) | Could |
| FR28 | Dashboard customization: users can customize dashboard layout, widgets, and metrics displayed based on their role and preferences | Could |

# 4 Requirements Specification (Using template)


| ID | Specification | Priority |
|----|---------------|----------|
| FR1 | The system **shall** support authentication (sign-up, login, password reset), assign roles (Administrator, Fleet Manager, Mechanic, Driver), and restrict access to features and data by role. | Must |
| FR2 | The system **shall** allow users to register and manage fleet vehicles (license plate, VIN, make, model, year, type, status) with full CRUD, list view, filtering and search, and enforce unique license plate and VIN. | Must |
| FR3 | The system **shall** display a monitoring dashboard with near real-time fleet status: vehicle counts by status, recent alerts, upcoming maintenance, and key metrics, with role-based content. | Must |
| FR4 | The system **shall** allow users to plan, record, and track maintenance tasks (vehicle, type, schedule, assignee, status) and support decisions without automatically scheduling maintenance. | Must |
| FR5 | The system **shall** display complete maintenance history per vehicle (dates, types, assignees, costs, docs), allow document uploads and filtering, and preserve history on vehicle soft-delete. | Must |
| FR6 | The system **shall** display a per-vehicle health indicator (green/yellow/red) derived from vehicle data, maintenance, and predictions, with explanation on demand in list, detail, and dashboard. | Must |
| FR7 | The system **shall** send alerts and notifications (email and/or in-app), provide a notification center with read/dismiss, and allow users to configure notification preferences. | Must |
| FR8 | The system **should** allow users to configure alert triggers and thresholds (e.g. days until maintenance, confidence levels), with default rules and optional scope (global or per vehicle/type). | Should |
| FR9 | The system **shall** provide a failure prediction engine that produces recommendations (not automatic decisions) with vehicle, failure type, confidence, timeframe, and allow users to view, dismiss, or resolve. | Must |
| FR10 | The system **should** label predictions with criticality (Low, Medium, High, Critical), support filtering and sorting by criticality, and highlight critical items in dashboard and alerts. | Should |
| FR11 | The system **should** suggest maintenance dates and priorities from vehicle and prediction data, display suggestions in a dedicated list, and allow users to accept, modify, or dismiss (no automatic scheduling). | Should |
| FR12 | The system **should** generate standard reports (maintenance summary, vehicle status, costs) with date and filter options, charts, and export (PDF/CSV) to support decision-making. | Should |
| FR13 | The system **should** analyze failure trends over time (by vehicle, component, period), show patterns and anomalies, and allow comparison and filtering by date, vehicle, and component. | Should |
| FR14 | The system **should** generate cost and savings reports (by period, vehicle, type), compare preventive vs corrective costs, show trends and ROI, and notify when costs exceed budget thresholds. | Should |
| FR15 | The system **could** allow users to compare performance metrics (availability, cost per km, failure rate) between two or more vehicles with side-by-side or chart view and optional export. | Could |
| FR16 | The system **could** allow users to export vehicles, maintenance, and predictions (CSV/Excel) with filters and date range, with optional async handling for large exports and export history. | Could |
| FR17 | The system **could** suggest routes and alternatives from vehicle condition and constraints; the user chooses the final route and the system does not assign routes automatically. | Could |
| FR18 | The system **could** ingest and visualize sensor data (temperature, vibration, pressure, etc.) from API, file, or manual entry, with time-series display and optional alerts and prediction input. | Could |
| FR19 | The system **could** ingest and use GPS and driving data (location, speed, mileage, patterns) for context in predictions and reports, with optional map display and driving-pattern analysis. | Could |
| FR20 | The system **could** allow users to manage spare parts and inventory (stock, usage, reorder points, low-stock alerts and reorder suggestions) without automatically purchasing; user confirms. | Could |
| FR21 | The system **shall** allow users to view and update their profile (name, email, phone, preferences, notification settings), change password with current-password check, and validate contact formats. | Must |
| FR22 | The system **should** allow administrators to define and manage vehicle types (name, intervals, requirements), assign vehicles to types, and use types for maintenance suggestions and lists. | Should |
| FR23 | The system **should** allow users to create and manage reusable maintenance templates and apply them when creating tasks (pre-filled data), with list, search, and filter. | Should |
| FR24 | The system **should** generate and track work orders for maintenance tasks (number, assignee, status, dates), allow status updates and notes, and provide list, filters, and reports. | Should |
| FR25 | The system **should** track regulatory compliance (inspections, certifications, licenses) with expiration dates, send expiration alerts, allow document uploads, and provide per-vehicle and fleet compliance views and reports. | Should |
| FR26 | The system **could** allow users to manage supplier data (contact, parts supplied, pricing), link suppliers to parts, and support comparison and selection for procurement. | Could |
| FR27 | The system **could** record user actions and system events in an audit log (who, what, when, entity, IP), with view, filters, export, and configurable retention. | Could |
| FR28 | The system **could** allow users to customize dashboard layout and widgets (add, remove, resize, rearrange), with per-user preferences and optional role-based defaults. | Could |

