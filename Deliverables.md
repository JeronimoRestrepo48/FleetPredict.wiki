<details>

<summary>Deliverable 1 – FleetPredict Pro (Project Definition)</summary>

## 1 Introduction

### 1.1 Product perspective

**FleetPredict Pro** is a predictive fleet maintenance web application where fleet managers, mechanics, administrators, and drivers can monitor vehicle status, plan and track maintenance, view maintenance history, and receive recommendations for potential failures. The system **supports** human decision-making with insights, predictions, and suggestions; it does **not** make automatic operational decisions.

The solution is built as a Django monolithic application (MVT architecture) with SQLite. The architecture is monolithic: Django handles Models, Views, and Templates in a single application.

**Deployment context (future)** Runs in any Python 3.10+ container (Docker or local venv).

**Interfaces**
- HTML templates rendered server-side; Bootstrap 5 for UI; session-based authentication.

**External services (future)**
- Telemetry APIs for sensor data (temperature, vibration, pressure).
- GPS/tracking APIs for driving data.
- Optional: ML models (TensorFlow/PyTorch, Scikit-learn) for failure prediction.

**Resource footprint**
- < 512 MB RAM and < 200 MB disk for backend on a small cloud VM.
- Single Django process; Bootstrap via CDN.

**Data scope**
- Vehicle data, maintenance records, user profiles, and non-sensitive operational metrics. Passwords hashed; no plain-text credentials.

**System constraints**
- **a) System interfaces:** HTML form submissions; server-rendered pages.
- **b) User interfaces:** Web browser (Chrome, Firefox, Safari, Edge); Bootstrap 5 responsive design.
- **c) Hardware interfaces:** None for MVP; future IoT sensors via API.
- **d) Software interfaces:** SQLite; Python 3.10+ only.
- **e) Communications interfaces:** HTTPS; form submissions.
- **f) Memory:** Designed for typical fleet sizes (50–500 vehicles).
- **g) Operations:** Deployable on cloud VMs or containers.
- **h) Site adaptation:** English UI; configurable time zones.

---

### 1.2 Product functions

- Register, log in, and log out with role-based access (Administrator, Fleet Manager, Mechanic, Driver).
- Register and manage fleet vehicles (CRUD, list, filter, search).
- View monitoring dashboard (fleet status, metrics, upcoming maintenance).
- Plan, record, and track maintenance tasks (schedule, assignee, status).
- View maintenance history per vehicle with document attachments.
- Manage user profile (name, phone, preferences, notification settings).
- Vehicle health indicators (green/yellow/red) and failure prediction recommendations (future sprints).
- Alerts and notifications (email and/or in-app) for maintenance due and critical events.
- Analysis and reports (maintenance summary, costs, vehicle status).
- Data export (CSV/Excel) for external analysis.

---

### 1.3 User characteristics

**Primary users:**
- **Fleet Managers** – Responsible for operations; need visibility across the fleet, reports, and planning. Technical level: medium; use web daily.
- **Chief Mechanics / Maintenance Supervisors** – Coordinate maintenance; need detailed task and history data. Technical level: medium; comfortable with forms and lists.

**Secondary users:**
- **Vehicle Drivers** – Receive alerts, report issues; read-mostly access. Technical level: basic; prefer simple interfaces.
- **Administrators** – Manage users, roles, and configuration. Technical level: high.

**General characteristics:**
- Mid-size to large companies (50–500+ vehicles).
- Educational level: secondary education or higher.
- Use desktop/tablet; stable internet connection expected.
- No specific accessibility constraints beyond WCAG AA contrast and readable text.

---

### 1.4 Limitations

- **a) Regulatory policies:** Maintenance records must be retained for audit purposes; soft delete for vehicles.
- **b) Hardware limitations:** No direct hardware interfaces in MVP; sensor data via API only.
- **c) Interfaces to other applications:** REST API only; no ERP/telemetry integration in Sprint 1.
- **d) Parallel operation:** Single-instance deployment; no multi-tenant isolation in first release.
- **e) Audit functions:** No full audit log in Sprint 1; planned for later sprint.
- **f) Control functions:** System provides recommendations; users make final decisions.
- **g) Signal handshake protocols:** N/A for web application.
- **h) Quality requirements:** Target < 2 s response time; no formal reliability SLA in MVP.
- **i) Criticality of the application:** Operational support tool; not safety-critical.
- **j) Safety and security considerations:** Session-based authentication; CSRF protection; HTTPS; password hashing.
- **k) Physical/mental considerations:** UI readable at English B1–B2 level; WCAG AA contrast.

---

## 2 References

| # | Source | Short note |
|---|--------|------------|
| 1 | Django – docs.djangoproject.com | MVT framework |
| 2 | Bootstrap 5 – getbootstrap.com | UI framework |
| 3 | SQLite – sqlite.org | Database |
| 4 | ISO/IEC/IEEE 29148 | Requirements-engineering guidance |
| 5 | WCAG 2.1 – Contrast AA | Accessibility target |
| 6 | PEP 8 Style Guide | Coding conventions |
| 7 | Django CSRF Protection | Built-in security |
| 8 | GitHub Markdown / Wiki Syntax | Documentation format |

---

## 3 Specific Requirements

Each requirement shall possess the following characteristics: **Necessary**, **Implementation Free**, **Unambiguous**, **Consistent**, **Complete**, **Singular**, **Feasible**, **Traceable**, and **Verifiable**.

### 3.1 Functional Requirements (FR)

| ID | Requirement (exact wording) | Priority | Sprint |
|----|-----------------------------|----------|--------|
| FR1 | IF the user enters incorrect credentials during login THEN THE system SHALL display an authentication error message | Must | S1 |
| FR2 | THE FleetPredict Pro application SHALL support user authentication including sign-up, login, and logout | Must | S1 |
| FR3 | THE system SHALL assign roles to users (Administrator, Fleet Manager, Mechanic, Driver) and control access to features based on role | Must | S1 |
| FR4 | THE FleetPredict Pro application SHALL PROVIDE users WITH THE ABILITY TO register and manage fleet vehicles with CRUD operations | Must | S1 |
| FR5 | THE system SHALL store vehicle data including license_plate, VIN, make, model, year, type, and status | Must | S1 |
| FR6 | THE FleetPredict Pro application SHALL display a list view of vehicles with filtering and search capabilities | Must | S1 |
| FR7 | THE system SHALL display a monitoring dashboard showing fleet status, vehicle count, vehicles by status, and key metrics | Must | S1 |
| FR8 | THE system SHALL show upcoming maintenance and recent alerts on the dashboard | Must | S1 |
| FR9 | THE FleetPredict Pro application SHALL PROVIDE users WITH THE ABILITY TO plan, record, and track maintenance tasks | Must | S1 |
| FR10 | THE system SHALL store maintenance data including vehicle, type, scheduled_date, assignee, status, and notes | Must | S1 |
| FR11 | THE system SHALL track maintenance status as Scheduled, In Progress, Completed, Cancelled, or Overdue | Must | S1 |
| FR12 | THE FleetPredict Pro application SHALL display complete maintenance history for each vehicle with dates, types, costs, and documentation | Must | S1 |
| FR13 | THE system SHALL ALLOW users to upload and attach documents to maintenance records | Must | S1 |
| FR14 | THE FleetPredict Pro application SHALL PROVIDE users WITH THE ABILITY TO view and update their profile information | Must | S1 |
| FR15 | THE system SHALL display a health indicator (green/yellow/red) for each vehicle to help users prioritize attention | Must | S2 |
| FR16 | THE system SHALL send alerts and notifications via email and/or in-app for maintenance due and critical events | Must | S2 |
| FR17 | THE FleetPredict Pro application SHALL PROVIDE a failure prediction engine that generates recommendations; users decide actions | Must | S2 |
| FR18 | THE system SHOULD let users configure when alerts are triggered (thresholds for metrics or due dates) | Should | S2 |
| FR19 | THE system SHOULD suggest maintenance dates and priorities; users confirm or modify | Should | S3 |
| FR20 | THE FleetPredict Pro application SHOULD generate standard reports (maintenance summary, costs, vehicle status) | Should | S3 |
| FR21 | THE system COULD let users export data (CSV/Excel) for external analysis | Could | S4 |
| FR22 | THE FleetPredict Pro application COULD provide route suggestions based on vehicle condition; users choose the route | Could | S4 |
| FR23 | THE system COULD ingest and visualize sensor data from vehicles | Could | S4 |
| FR24 | THE FleetPredict Pro application COULD record all user actions in an audit log | Could | S4 |
| FR25 | THE system SHALL NOT automatically schedule maintenance or assign routes; users make final decisions | Must | All |

---

### 3.2 Usability requirements

| ID | Requirement |
|----|-------------|
| US-01 | The web application shall use a consistent visual structure, color palette, and navigation across all pages. |
| US-02 | The dashboard shall load within 3 seconds under normal load conditions on a stable connection. |
| US-03 | The system shall provide clear feedback when actions succeed or fail (e.g., "Vehicle created successfully", "Invalid credentials"). |
| US-04 | The system shall display clear and useful error messages when validation fails or operations cannot be completed. |
| US-05 | A maintenance task shall be created within 2 seconds under normal load conditions. |

---

### 3.3 Logical Database Requirements (LDR)

| ID | Requirement |
|----|-------------|
| LDR-01 | A User entity shall store id, email (unique), password_hash, first_name, last_name, role (Administrator, Fleet Manager, Mechanic, Driver), is_active, date_joined. |
| LDR-02 | A UserProfile entity shall store id, user_id (FK → User, one-to-one), phone, preferences (JSON), notification_settings (JSON). |
| LDR-03 | A Vehicle entity shall store id, license_plate (unique), vin (unique), make, model, year, vehicle_type_id (FK), status, current_mileage, assigned_driver_id (FK → User), is_deleted, created_at. |
| LDR-04 | A MaintenanceTask entity shall store id, vehicle_id (FK → Vehicle), assignee_id (FK → User), title, maintenance_type, status, scheduled_date, completion_date, estimated_cost, actual_cost, notes, created_at. |
| LDR-05 | A MaintenanceDocument entity shall store id, task_id (FK → MaintenanceTask), file (path), filename, file_size; file uploads shall not exceed 10 MB. |

---

### 3.4 Design Constraints (DC)

| ID | Constraint |
|----|------------|
| DC-01 | Code shall follow PEP 8 and use consistent naming conventions (snake_case for Python). |
| DC-02 | CSRF middleware shall stay enabled site-wide for Django. |
| DC-03 | Only open-source packages may be added without prior approval. |
| DC-04 | Deployment shall run on Python 3.10+ compatible environments. |
| DC-05 | The UI shall be readable at English B1–B2 level and follow WCAG AA contrast guidelines. |

---

## 4 Video

[Video Entregable 1](https://youtu.be/Ubso7utsSQw)

---

### FleetPredict Pro – Video Script (5–7 min)

**0:00–0:15 – Opening & Project Name**

**Juan Esteban:** Hi, we're excited to present **FleetPredict Pro** – a predictive fleet maintenance system.

**Jerónimo:** Think of it as a platform that helps fleet managers and mechanics plan maintenance, monitor vehicles, and get recommendations—without the system making decisions for them.

---

**0:15–1:00 – Problem / Opportunity / Need**

**Jerónimo:** Transportation companies lose millions each year due to unexpected breakdowns and reactive maintenance. They lack visibility into the real condition of their vehicles.

**Valentina:** Fleet managers need a single place to see fleet status, plan maintenance, and receive alerts—but they want to keep control of the decisions.

**Juan Esteban:** Our opportunity: provide insights, predictions, and recommendations so managers and mechanics make informed decisions—not automatic ones.

---

**1:00–1:30 – Team Introduction**

**Juan Esteban:** We're a five-person team:

- **Paola Vallejo** – Product Owner / Lead Dev
- **Jerónimo Restrepo** – Developer
- **Valentina Hidalgo** – Developer
- **Juan Esteban Restrepo** – Developer
- **Samuel Granados** – Developer

**Samuel:** Together we're building a web app with Django REST Framework and React to support fleet maintenance decisions.

---

**1:30–2:30 – Proposed Solution / Value Proposal**

**Jerónimo:** FleetPredict Pro is a web application for fleet managers, mechanics, administrators, and drivers who need to monitor vehicles and plan maintenance effectively.

**Valentina:** It provides a monitoring dashboard, vehicle registry, maintenance management, and maintenance history per vehicle. The system suggests and recommends—users decide.

**Samuel:** Unlike purely reactive tools, FleetPredict Pro focuses on predictive insights while keeping human control. No automatic scheduling or routing.

---

**2:30–4:00 – Top 12 Functional Requirements**

**Juan Esteban (Must have):**

1. Secure sign-up, login, and logout with role-based access
2. Vehicle registry with CRUD and list view
3. Monitoring dashboard with fleet status and key metrics
4. Plan, record, and track maintenance tasks
5. Maintenance history per vehicle with document attachments
6. User profile management (name, phone, preferences)

**Jerónimo (Should / Could):**

7. Vehicle health indicators (green/yellow/red)
8. Alerts and notifications (email and/or in-app)
9. Failure prediction engine (recommendations; user decides)
10. Configurable alert thresholds
11. Maintenance scheduling suggestions (user confirms)
12. Reports and data export

---

**4:00–4:30 – Call to Action & Closing**

**Valentina:** We're now working on Sprint 1 and inviting early feedback.

**Juan Esteban:** Check the repo, star it, and tell us which feature you'd like to see next.

**Samuel:** Thanks for watching—and here's to smarter fleet maintenance with FleetPredict Pro!
</details>

<details>
<summary>Deliverable 2: Solution Design + Functionality Preview</summary>

## 1. Architecture & Data

### 1.1 Deployment Diagram

UML deployment diagram: integration of software, hardware, and networks. Each node shows technologies with name and version.

**FleetPredict Pro project technologies:**

| Node / element | Technology | Version / Notes |
|----------------|------------|-----------------|
| Load Balancer | Provider LB (ALB, Cloud Load Balancing, etc.) | HTTPS 443, WSS 443, SSL termination |
| Compute | VM or Container (EC2, Cloud Run, App Service, Render) | Python 3.10+, Daphne 4.x |
| Web framework | Django | 5.x |
| WebSockets | Django Channels | 4.x |
| Managed Database | PostgreSQL (RDS, Cloud SQL, Azure DB) | 15.x |
| Managed Redis | ElastiCache, Memorystore, Azure Cache | 6.x |
| Object Storage | S3, Cloud Storage, Blob | media, static, ML models |
| ML / prediction | scikit-learn, joblib | 1.3+ |
| PDF templates | LaTeX (pdflatex), Jinja2 | 3.1+ |

**Deployment diagram:**

[![](https://mermaid.ink/img/pako:eNqVVVlT2zAQ_is7esWExLGB5KEzJKGUTtKmcVo6jfug2EossCWPLHMU-O9dyW7IRVv0YK2017eH1o8kkjEjXbJI5V2UUKVh2gsF4CrK-VLRPAEuNFOCaZhd1tTPSsKsrwVTs5Cci9iSIVnj9ZS8q9hXbP7nFIainyiZMXiC91yxhbxHKqALqjgS5_GSbRgxVuHw8N1K33KYiEOxhTNKZRnDrG-3sZK3PDaqcHYVwBFc9Mf4PftVKob7BA0wteZmZYUhAJgZGEaJanZHH9bkzBr2MKShpDH0aEpFZIP6MJ2OA_C8NlwFdse7IBgCZizjgmouxUZcaxFsRiGzvNQIoV8Tn7BAGMW3EUgFfSk05WIDulkxZjIyPlbl2zGsSqE5pn02qYgtC2aNH3QiBQZXEdButJoHG6hXyPe6uMMyz0ytMdHBxeUeDwMUEww9VAR4jXvMkxGGXGLznTabzR2HZvUTKgRLC6N6TcVSrm5qG-g2kNEN02_AS_McZmd5nvLIFmgfYOvsxatvnY2-TR2gpU4c-DwZvcFjlsJsNASKz0UxE3Gxx2dwkzKqTB2KiN9wfWiP0Gq0D9D3tZynfF6d9mVqSKfsO-rm8SLF9r2Hj1xcU9cU8z9qWVfePLiqRJvsumyWbROyxa6SZNh1EK_yLcx_P4eMCrpk-KxHNREwdcsjtp23lUI8f5EdUE3ntNjb6hemzWWhl4oFX4bQ8jG1k4GZFNUAMZd_5sWg94YSRzRK2AuGCYv5viLbe8Rgdzi2bXWe0kLzvjVwBCOWSfVQaKnY392_ljujSs00-zy_xukAQXXeMhW0EUXQfgm81jqCXirniCpDhNRBa_hGIgewfTMcSWmxO862wNQT25T7KSTVgMThGJInHKGVyLC302prLTa-2Lmy6dq5DdrEIUvFY9Jd0LRgDslw7FJzJo9GOiQ6YRnmsYtkTNVNSELxjEo5FT-kzEhXqxLVlCyXycpImcf4ggacYj6z1a2y_46-xDFKuq7nWSOk-0juSfe41fDbnn_aabn-id_xfIc8oJDrN1w8uZ1Wq-Uenz475Jd12mycnvjtju91vGO36blexyEYIFZgVP2W7d_5-TelCTM3?type=png)](https://mermaid.live/edit#pako:eNqVVVlT2zAQ_is7esWExLGB5KEzJKGUTtKmcVo6jfug2EossCWPLHMU-O9dyW7IRVv0YK2017eH1o8kkjEjXbJI5V2UUKVh2gsF4CrK-VLRPAEuNFOCaZhd1tTPSsKsrwVTs5Cci9iSIVnj9ZS8q9hXbP7nFIainyiZMXiC91yxhbxHKqALqjgS5_GSbRgxVuHw8N1K33KYiEOxhTNKZRnDrG-3sZK3PDaqcHYVwBFc9Mf4PftVKob7BA0wteZmZYUhAJgZGEaJanZHH9bkzBr2MKShpDH0aEpFZIP6MJ2OA_C8NlwFdse7IBgCZizjgmouxUZcaxFsRiGzvNQIoV8Tn7BAGMW3EUgFfSk05WIDulkxZjIyPlbl2zGsSqE5pn02qYgtC2aNH3QiBQZXEdButJoHG6hXyPe6uMMyz0ytMdHBxeUeDwMUEww9VAR4jXvMkxGGXGLznTabzR2HZvUTKgRLC6N6TcVSrm5qG-g2kNEN02_AS_McZmd5nvLIFmgfYOvsxatvnY2-TR2gpU4c-DwZvcFjlsJsNASKz0UxE3Gxx2dwkzKqTB2KiN9wfWiP0Gq0D9D3tZynfF6d9mVqSKfsO-rm8SLF9r2Hj1xcU9cU8z9qWVfePLiqRJvsumyWbROyxa6SZNh1EK_yLcx_P4eMCrpk-KxHNREwdcsjtp23lUI8f5EdUE3ntNjb6hemzWWhl4oFX4bQ8jG1k4GZFNUAMZd_5sWg94YSRzRK2AuGCYv5viLbe8Rgdzi2bXWe0kLzvjVwBCOWSfVQaKnY392_ljujSs00-zy_xukAQXXeMhW0EUXQfgm81jqCXirniCpDhNRBa_hGIgewfTMcSWmxO862wNQT25T7KSTVgMThGJInHKGVyLC302prLTa-2Lmy6dq5DdrEIUvFY9Jd0LRgDslw7FJzJo9GOiQ6YRnmsYtkTNVNSELxjEo5FT-kzEhXqxLVlCyXycpImcf4ggacYj6z1a2y_46-xDFKuq7nWSOk-0juSfe41fDbnn_aabn-id_xfIc8oJDrN1w8uZ1Wq-Uenz475Jd12mycnvjtju91vGO36blexyEYIFZgVP2W7d_5-TelCTM3)

---

### 1.2 Component Diagram

Component diagram: software modules and their dependencies, with a description per module.

**Component diagram:**

[![](https://mermaid.ink/img/pako:eNqNVm2P2jgQ_iuWvzYgWJYW8uEkumyrPcF1BbR7uk2FTDIJXoIdOc623Gr_-43zhkOIdHwAe-aZt8czNm_UlwFQl4ax_OXvmdJk89kTBD9ptosUS_YEfmtQgsXk-b5azSEBEYDwOaQ_C7j5zF-YiOQs0_tnjxYbYnYetUB3eyYExOmC7xDll7sGZH2IgSlRIFKfH7ju5RLPEy9yF_NdDcc0PHGRcBgD6ERBwH1Nnhu7HnlU8gVwdSdFyCMraMAVyrkUNQN5KqA1F1FqEimX_eSEecw_O-Thr_Vmtljcz7ezx8e1Q5YP8_ni_mm2um-U8321MPaZikvblcw0kABCLriJ2Kx-tv76gHCWRryAl4yRmJ1ANbFYhcbzwaJ8Q2ax2ya4hTSVCPZEJhSwgLAYlE6JLzOhm2SXZZFe74881Q6VSatDZWXRfSpZismTZ5YkaT9f2wzhfomNGBuejvnCzYVO_o2OQx5Dk1SU_-Dwy1i8ml-XxDLiwiEKIp5qY5t02H2R6mjsQvPrEoYt2g0u8irYqWJecdcFOM9EjSg8djP1Cnvux1CRVW2tvH4UohZlpdypFptTAg72QLmdmR44KyGGI2h1apRcKi-pRUYd7FjNeOyUvXTNbA3qlWPv5eNSLF2iq0DbhGlzg6QmJyE1D7nP2gNQVbcwlcUuKYdX4omGwHSm4CoeuzDNjthYxSQUa5c8wW4t_QPoqzHOh2sX_j9wVaWdFNjg5aI72wbO6ozmRdjlzbpNbUjtvbvLjozj1AomfCgbzZJYTC2NtNVpyzN2w9KDOVBbBMckZhob8UmqwzcVgGqwn0OvtpiPl5WxK1qtbXQxutrExgYrwrXh1rmdY15zeRVyjbaApfudZCooSav39juIshZj-fCtMjOdsyzgeiGjRr7G6IKS2nc1cobmchrM1KDYeGq5saquvXZXpCCR5mko6il3lsdVLrlIzZep3hZY5F-h3-ZMPs6_fNc8JyAJwm1m1i5ZsA38TT6QP7l4YTcNAytKnnjloJV38z1HZP6YdOiqu7NDbXV8B6I-gg59SVehLZ64dtyzvBXwrLqIdFY0QtRvw1VvDe2FQ3veW27PXW2pqEMjxQPqhixOwaF4n6AT3NM3Y-VRvcd73aMuLgOmDh71xDsaJUz8I-WRulplaKZkFu1rJ1kS4KTOOcPmO9ZS00Cg7syfE-oOp6PcCXXf6G_q9m76g9FoOp5OP01Gt4PBxzGqTwibDPtjFE1uh9OPw8Fk-undof_mgYf9wXA8mIyG09ub8XAwHd44FM8Mn5Bl8Xc3_9f7_h_KQpZu?type=png)](https://mermaid.live/edit#pako:eNqNVm2P2jgQ_iuWvzYgWJYW8uEkumyrPcF1BbR7uk2FTDIJXoIdOc623Gr_-43zhkOIdHwAe-aZt8czNm_UlwFQl4ax_OXvmdJk89kTBD9ptosUS_YEfmtQgsXk-b5azSEBEYDwOaQ_C7j5zF-YiOQs0_tnjxYbYnYetUB3eyYExOmC7xDll7sGZH2IgSlRIFKfH7ju5RLPEy9yF_NdDcc0PHGRcBgD6ERBwH1Nnhu7HnlU8gVwdSdFyCMraMAVyrkUNQN5KqA1F1FqEimX_eSEecw_O-Thr_Vmtljcz7ezx8e1Q5YP8_ni_mm2um-U8321MPaZikvblcw0kABCLriJ2Kx-tv76gHCWRryAl4yRmJ1ANbFYhcbzwaJ8Q2ax2ya4hTSVCPZEJhSwgLAYlE6JLzOhm2SXZZFe74881Q6VSatDZWXRfSpZismTZ5YkaT9f2wzhfomNGBuejvnCzYVO_o2OQx5Dk1SU_-Dwy1i8ml-XxDLiwiEKIp5qY5t02H2R6mjsQvPrEoYt2g0u8irYqWJecdcFOM9EjSg8djP1Cnvux1CRVW2tvH4UohZlpdypFptTAg72QLmdmR44KyGGI2h1apRcKi-pRUYd7FjNeOyUvXTNbA3qlWPv5eNSLF2iq0DbhGlzg6QmJyE1D7nP2gNQVbcwlcUuKYdX4omGwHSm4CoeuzDNjthYxSQUa5c8wW4t_QPoqzHOh2sX_j9wVaWdFNjg5aI72wbO6ozmRdjlzbpNbUjtvbvLjozj1AomfCgbzZJYTC2NtNVpyzN2w9KDOVBbBMckZhob8UmqwzcVgGqwn0OvtpiPl5WxK1qtbXQxutrExgYrwrXh1rmdY15zeRVyjbaApfudZCooSav39juIshZj-fCtMjOdsyzgeiGjRr7G6IKS2nc1cobmchrM1KDYeGq5saquvXZXpCCR5mko6il3lsdVLrlIzZep3hZY5F-h3-ZMPs6_fNc8JyAJwm1m1i5ZsA38TT6QP7l4YTcNAytKnnjloJV38z1HZP6YdOiqu7NDbXV8B6I-gg59SVehLZ64dtyzvBXwrLqIdFY0QtRvw1VvDe2FQ3veW27PXW2pqEMjxQPqhixOwaF4n6AT3NM3Y-VRvcd73aMuLgOmDh71xDsaJUz8I-WRulplaKZkFu1rJ1kS4KTOOcPmO9ZS00Cg7syfE-oOp6PcCXXf6G_q9m76g9FoOp5OP01Gt4PBxzGqTwibDPtjFE1uh9OPw8Fk-undof_mgYf9wXA8mIyG09ub8XAwHd44FM8Mn5Bl8Xc3_9f7_h_KQpZu)

**Module summary:**

| Module | Description | Dependencies |
|--------|-------------|--------------|
| **apps.users** | Authentication, profiles, roles (Administrator, Fleet Manager, Mechanic, Driver). User and UserProfile models. | Django auth, sessions |
| **apps.vehicles** | Vehicle registry, types, telemetry, alerts, failure prediction (ML), email notifications. | users, dashboard, scikit-learn, joblib |
| **apps.maintenance** | Maintenance tasks, templates, work orders, history, document attachments. | users, vehicles |
| **apps.dashboard** | Dashboards by role, alerts, predictions, alert rules, audit log. | users, vehicles, maintenance |
| **apps.reports** | PDF reports (LaTeX + Jinja2), trends, costs, comparisons. | users, vehicles, maintenance |
| **fleetpredict** | Django config (settings, urls, ASGI/WSGI), context processors (unread alerts count). | All apps |

---

### 1.3 Data Model (RDS)

Relational model (RDS) in standard notation. Entities and relationships per the project’s Django models.

**Entity-relationship diagram:**

```mermaid
erDiagram
    User ||--o| UserProfile : "1:1 profile"
    User ||--o{ Vehicle : "created_by"
    User ||--o{ Vehicle : "assigned_driver"
    User ||--o{ MaintenanceTask : "assignee"
    User ||--o{ MaintenanceTask : "created_by"
    User ||--o{ AuditLog : "user"
    User ||--o{ MaintenanceDocument : "uploaded_by"
    User ||--o{ MaintenanceComment : "user"
    User ||--o{ WorkOrder : "assignee"

    VehicleType ||--o{ Vehicle : "vehicle_type"
    Vehicle ||--o{ VehicleTelemetry : "telemetry"
    Vehicle ||--o{ VehicleAlert : "alerts"
    Vehicle ||--o{ MaintenanceTask : "maintenance_tasks"
    Vehicle ||--o{ ComplianceRequirement : "compliance"

    MaintenanceTask ||--o{ MaintenanceDocument : "documents"
    MaintenanceTask ||--o{ MaintenanceComment : "comments"
    MaintenanceTask ||--o| WorkOrder : "1:1 work_order"

    User {
        int id
        string email
        string password_hash
        string first_name
        string last_name
        string role
        bool is_active
        datetime date_joined
    }

    UserProfile {
        int id
        int user_id
        string phone
        json preferences
        json notification_settings
    }

    VehicleType {
        int id
        string name
        text description
        int maintenance_interval_days
        int maintenance_interval_km
    }

    Vehicle {
        int id
        string license_plate
        string vin
        string make
        string model
        int year
        int vehicle_type_id
        string status
        int current_mileage
        int assigned_driver_id
        int created_by_id
        bool is_deleted
    }

    VehicleTelemetry {
        int id
        int vehicle_id
        datetime timestamp
        decimal engine_temp
        decimal fuel_level
        json payload
    }

    VehicleAlert {
        int id
        int vehicle_id
        string alert_type
        string severity
        text message
        decimal confidence
        string timeframe_text
        datetime created_at
        datetime read_at
        string suggestion_status
    }

    MaintenanceTask {
        int id
        int vehicle_id
        int assignee_id
        int created_by_id
        string title
        string maintenance_type
        date scheduled_date
        string status
        string priority
        date completion_date
        decimal estimated_cost
        decimal actual_cost
    }

    MaintenanceTemplate {
        int id
        string name
        string maintenance_type
        int estimated_duration
        json steps
    }

    MaintenanceDocument {
        int id
        int task_id
        string file
        string filename
        int file_size
        int uploaded_by_id
    }

    MaintenanceComment {
        int id
        int task_id
        int user_id
        text content
        datetime created_at
    }

    WorkOrder {
        int id
        int task_id
        int assignee_id
        string status
        date due_date
    }

    ComplianceRequirement {
        int id
        int vehicle_id
        string requirement_type
        string name
        date expiration_date
    }

    AlertRule {
        int id
        string name
        int value_int
        bool enabled
    }

    AuditLog {
        int id
        int user_id
        string action
        string model_name
        string object_id
        string message
        datetime created_at
    }

    Playbook {
        int id
        string alert_type
        string name
        json steps
    }

    Runbook {
        int id
        string alert_type
        string action_type
        json params
    }
```
**Description of the Data Model**

The diagram above is the **relational data model (RDS)** for FleetPredict Pro. It shows how persistent data is structured and how entities relate to each other.

- **Core identity and access:** **User** and **UserProfile** form the identity layer. Each user has one profile (1:1). Users create vehicles, are assigned as drivers, and are linked to maintenance tasks (assignee, created_by), documents, comments, work orders, and audit logs.

- **Fleet and telemetry:** **VehicleType** defines categories (e.g. truck, sedan). **Vehicle** belongs to one type and has many **VehicleTelemetry** readings and **VehicleAlert** records. Vehicles also have **ComplianceRequirement** rows (inspections, certifications, etc.). **Playbook** and **Runbook** store SOC procedures and actions by alert type.

- **Maintenance:** **MaintenanceTask** is the central entity: it is tied to a vehicle, an assignee, and a creator. Each task can have many **MaintenanceDocument** attachments and **MaintenanceComment** entries, and optionally one **WorkOrder** (1:1). **MaintenanceTemplate** holds reusable task templates (no direct relation drawn; used when creating tasks).

- **Dashboard and reporting:** **AlertRule** holds global alert thresholds. **AuditLog** records user actions (create, update, delete, login, logout) with user, action, model, object id, and timestamp.

Primary keys and foreign keys are implied by the relationship lines (e.g. `user_id` in UserProfile references User). The model supports role-based access (User.role), vehicle health (alerts and telemetry), maintenance history, and auditability.

## 2. Mockups

### FR6 - Vehicle health indicators
<img width="1920" height="600" alt="Captura desde 2026-03-03 08-26-51" src="https://github.com/user-attachments/assets/7a065e8d-d193-401d-bbed-015fdf8ef5ba" />

### FR9 - Failure prediction engine
<img width="1920" height="600" alt="Captura desde 2026-03-03 08-27-52" src="https://github.com/user-attachments/assets/0194110b-8d75-480b-bf16-546728a70768" />

### FR8 - Alert configuration
<img width="1920" height="600" alt="Captura desde 2026-03-03 08-26-02" src="https://github.com/user-attachments/assets/067b4054-9b01-4c14-8fc3-9e31d6e5d133" />

### FR7 - Send notifications
</details>