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

| Node / element | Technology | Version |
|----------------|------------|---------|
| Application server | Python | 3.10+ |
| Web framework | Django | 5.x |
| ASGI server | Daphne | 4.x |
| Database | SQLite (dev) / PostgreSQL (prod) | 3.x / 15.x |
| Messaging (WebSockets) | Redis (prod) / In-Memory (dev) | 6.x / — |
| HTTP client | Browser (Chrome, Firefox, Safari, Edge) | — |
| ML / prediction | scikit-learn, joblib | 1.3+ |
| PDF templates | LaTeX (pdflatex), Jinja2 | — / 3.1+ |

**Deployment diagram:**

[![](https://mermaid.ink/img/pako:eNp9U9tu2zAM_RVCTw3qeHHsXOyHAU26S4cEyJYAG2btQbGZWI0tubLcNmv775Nlo0jbbXoRRerwHJLSA0lkiiQiu1zeJRlTGjYzKsCsqt7uFSszSHKOQkM8t_uvNtqsmZJ3FaqYks6iVJzNMyULdOAjV7iT9w6s2Y4p7sCHdI89Sjo8ipSKV0Qmwy0qiC_KMucJ01yKzndCujrqTArD2Rrgu97g_Dltsy6vmdhLc6M1YOTev4wbLoFN3BoQmLgRfrH-dNV7cbFj6Pffdzlfc7Qhm-XfVaVMM4hXqCpeaRQJAhMp3NRYY3WqahafUbL-uuAawYd3sJKV3is0HvBGjcB061Y3uQn7Rib0TrDfMOWVKcjuMG7rmWdMCMwhZ0fD3TOuK9FfYiHVEbiAFG__O4wih3i5sFoVllLpU7HrQ45MNVOoEn7gum-P4Ln-ueG5ltucb9vTaT8XbIM_DMbuUKa7nGlstH7h4poNm1Ge_01T97qabj9S8nmzWa1Nf77jdi2TA2pKHl8MoRurnc3sjcv26I23K-iN30olDtkrnpJox_IKHVKgKlhzJg8NgBKdYYGURMZMmTpQQsWTAZVM_JSyIJFWtYEpWe-z5yR1aR4GXnJm2l08e5UpG9Vc1kKTaDq1OUj0QO5J5Acjdxz6oTeYBKPpMAhHDjmSyAs9NxxMRuPhcOz7gT-ZPjnkt6UduBM_nITDyaABDL0gcIipXku1bD-9_ftPfwDeKjtp?type=png)](https://mermaid.live/edit#pako:eNp9U9tu2zAM_RVCTw3qeHHsXOyHAU26S4cEyJYAG2btQbGZWI0tubLcNmv775Nlo0jbbXoRRerwHJLSA0lkiiQiu1zeJRlTGjYzKsCsqt7uFSszSHKOQkM8t_uvNtqsmZJ3FaqYks6iVJzNMyULdOAjV7iT9w6s2Y4p7sCHdI89Sjo8ipSKV0Qmwy0qiC_KMucJ01yKzndCujrqTArD2Rrgu97g_Dltsy6vmdhLc6M1YOTev4wbLoFN3BoQmLgRfrH-dNV7cbFj6Pffdzlfc7Qhm-XfVaVMM4hXqCpeaRQJAhMp3NRYY3WqahafUbL-uuAawYd3sJKV3is0HvBGjcB061Y3uQn7Rib0TrDfMOWVKcjuMG7rmWdMCMwhZ0fD3TOuK9FfYiHVEbiAFG__O4wih3i5sFoVllLpU7HrQ45MNVOoEn7gum-P4Ln-ueG5ltucb9vTaT8XbIM_DMbuUKa7nGlstH7h4poNm1Ge_01T97qabj9S8nmzWa1Nf77jdi2TA2pKHl8MoRurnc3sjcv26I23K-iN30olDtkrnpJox_IKHVKgKlhzJg8NgBKdYYGURMZMmTpQQsWTAZVM_JSyIJFWtYEpWe-z5yR1aR4GXnJm2l08e5UpG9Vc1kKTaDq1OUj0QO5J5Acjdxz6oTeYBKPpMAhHDjmSyAs9NxxMRuPhcOz7gT-ZPjnkt6UduBM_nITDyaABDL0gcIipXku1bD-9_ftPfwDeKjtp)

---

### 1.2 Component Diagram

Component diagram: software modules and their dependencies, with a description per module.

**Component diagram:**

[![](https://mermaid.ink/img/pako:eNqNVF1v0zAU_SuWn0B4pe3SNs0DEqwCgTZpGuNDNBNyYyfxltrRtcM2qv13rpNmTVKQyEObe889557rj-xoYoSkEU0Lc5_kHBw5v4o1wcdWmwx4mZO0kNKVIIVKHFl3o5um0j9CgUycMppcvztkz4xOVbaOqZXOKZ1ZRioobBzrt58_fHz9DX9ietOrd_LBISFp3n6WYBJprQFPelFpkFwQXkhwliSm0u7lUAAbkpOTN61Wg0ktYj2Yi5elJevVLdeZqYOOzhcrwaINnx5VPvCeK5czgo5SVUgcBQz-eVu-mtWcywbsm_oqc5Vgaav3ax8jtYUYcbKQW-ngkWG6GZCRi3NGtHEqVQn3i2t7uhdc4Yia60S20ttDCmWuub2rpbdlwR12wdy9gTtiQOBIjAiT9CVX3OYbw0G0gqJNIPUZtGTzWE_f9bo_E96lT0NVj8UroRwpTNZrcyVLg6S2CTQhsi5X78k5v5bfX31S-pZPvZID3D2USox1B7edHa03q97zdjmH-c5KDaHnoYbA3mOTboX_rtZDB4Kd4v-Be117N8-jtbt_YP3Zj-Aj00cVA2dH-N4aZTQDJWiU8sJKRrcS8NRhTHeeGFOX40GOaYSvgsNdTGP9hKSS6x_GbGnkoEIamCrLn0WqUuABXSmOV_NQgnss4czfchqFtQKNdvSBRrPlaBHMxsE0nM4ni9l4xugjjZbhaBpOZqeL02AWBMEkfGL0d91yPArn88V4PjmdhmG4WAaM4lzOwEXz9as_gk9_ALb2qes?type=png)](https://mermaid.live/edit#pako:eNqNVF1v0zAU_SuWn0B4pe3SNs0DEqwCgTZpGuNDNBNyYyfxltrRtcM2qv13rpNmTVKQyEObe889557rj-xoYoSkEU0Lc5_kHBw5v4o1wcdWmwx4mZO0kNKVIIVKHFl3o5um0j9CgUycMppcvztkz4xOVbaOqZXOKZ1ZRioobBzrt58_fHz9DX9ietOrd_LBISFp3n6WYBJprQFPelFpkFwQXkhwliSm0u7lUAAbkpOTN61Wg0ktYj2Yi5elJevVLdeZqYOOzhcrwaINnx5VPvCeK5czgo5SVUgcBQz-eVu-mtWcywbsm_oqc5Vgaav3ax8jtYUYcbKQW-ngkWG6GZCRi3NGtHEqVQn3i2t7uhdc4Yia60S20ttDCmWuub2rpbdlwR12wdy9gTtiQOBIjAiT9CVX3OYbw0G0gqJNIPUZtGTzWE_f9bo_E96lT0NVj8UroRwpTNZrcyVLg6S2CTQhsi5X78k5v5bfX31S-pZPvZID3D2USox1B7edHa03q97zdjmH-c5KDaHnoYbA3mOTboX_rtZDB4Kd4v-Be117N8-jtbt_YP3Zj-Aj00cVA2dH-N4aZTQDJWiU8sJKRrcS8NRhTHeeGFOX40GOaYSvgsNdTGP9hKSS6x_GbGnkoEIamCrLn0WqUuABXSmOV_NQgnss4czfchqFtQKNdvSBRrPlaBHMxsE0nM4ni9l4xugjjZbhaBpOZqeL02AWBMEkfGL0d91yPArn88V4PjmdhmG4WAaM4lzOwEXz9as_gk9_ALb2qes)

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

</details>