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

> Wiki: [https://github.com/JeronimoRestrepo48/FleetPredict/wiki](https://github.com/JeronimoRestrepo48/FleetPredict/wiki)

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
| Managed Database | SQLite (RDS, Cloud SQL, Azure DB) | 15.x |
| Managed Redis | ElastiCache, Memorystore, Azure Cache | 6.x |
| Object Storage | S3, Cloud Storage, Blob | media, static, ML models |
| ML / prediction | scikit-learn, joblib | 1.3+ |
| PDF templates | LaTeX (pdflatex), Jinja2 | 3.1+ |

**Deployment diagram:**

<img width="1788" height="700" alt="despliegue" src="https://github.com/user-attachments/assets/4929aa78-3f93-44b2-af61-5476c394eab2" />

**Link:** https://acortar.link/JhEr9G

**Data flow summary (deployment diagram):**

- **Client → Backend (data sent to the backend):** Browsers send **HTTPS GET** (pages, lists, filters, API), **HTTPS POST** (login, forms, CRUD for vehicles, maintenance, users), and **WSS** to subscribe to live telemetry per vehicle (`/ws/telemetry/subscribe/<id>/`). The telemetry source (simulator or IoT gateway) sends **WSS** messages to `/ws/telemetry/` with JSON payloads (vehicle_id, engine_temp, fuel_level, mileage, etc.).
- **Backend consumption:** The app server (Daphne/ASGI) receives HTTP and WebSocket connections from the load balancer. It **reads/writes SQLite** (ORM) for users, vehicles, telemetry, alerts, maintenance tasks, and audit logs; **publishes to Redis** channel layers to broadcast telemetry updates to subscribed browsers; **reads** the ML model and training data from object storage and **writes** media uploads; and **sends** alert emails via SMTP when needed.
- **Backend → Client (data sent to the client):** The server responds with **HTML** (rendered pages) and **WebSocket frames** (real-time telemetry pushed to subscribed browsers). Browsers also load **CSS/JS** from Bootstrap CDN via GET.
---

### 1.2 Component Diagram

Component diagram: software modules and their dependencies, with a description per module.

**Component diagram:**

[![](https://mermaid.ink/img/pako:eNrNWO2O2kYUfZWRo1Stala2AWOQEolg2N0EE2ovJGqpogEP4KyxydjO7uZD6o-qqvqhpk2UqJGqqlLaPkL7u4-SF2gfoXdsY4zBsO2PzZJNxNrn3HPnzMydm3nMjVyTcDVubLsnoymmPjq6MXAQfK5eRW9ffAY_yPDPbMuZxL9ehp8ow5GNPU8lY0TJgw4MAx6NLduuXRFJEZfHvOdT95jUrpRwlYwXvxZOLNOf1sS98vyUH7m2S2tXRiNSAsDYdfyCZz0iNVGcn2Y08Hx-wz1FiYYwloRiOdGQTBlXsxpLBayMFKJkQs4gZztMPA6JJVwSkpAilgVFyA1ZIRCyuD3phxY5iZyJFUxpKJKUQmUpuEmBKFjarhD4lp1WkLCIBZwoKEJZEPMViDJUKmS7Ajn1VycXFKTlGGS5VMJ4y-QOi1XTHG7XGI0nmQXE_iQa5XI5f2ZBPBs7u4H05ke9Q72pNTtHBnrn28YLhhOK51OWloE-GXD__Pz8a4RagTPyLdfBNtLJg8CiZEYc3xtwn0Y09jHhaQhCbX35NAm4r3fv9Qw9ivn9G9TzCF0NwD66-D4AWrqI_voD6a5NCkPsEXMwcDBsRM9DI7CTujYQP8gwpZgqhVwWHs2pC3NGgD3DDp6ESa8yiWPm5NpvHkS5vn6F-mRqjWyyIV0p1mSSMQrUKJlYsCbONmQpRwSZEQ4Itv0p4C3HtEbYd0NDsoxKxKgwhsHyHTiO61tjxgC3N1GUiKIwSt0m1AcOGDe2JgENSRs41YhTZZwWtuyAspHMKYHU1in5vmmdo8i3F78jDVuOTxzsjMi6daVIsMQE08D8yQpp5YhWDg0El12wGfKE2X4Y-3_ORFUjnuDnXyEVe9Ohi6m5nmYx0iuGabqOBYJw3oGkmeJsEgy_ZHd743andbh_iU7L9Z3faO0zX96-_vHvP79DqEvd-7CvUSNcP-fY8QaQPeL74JK3Nz9bYfTgXUDtted1eI69iZV93ujCC7blodDfC5ejy6qAm6ocG21Wb9Y7-7dRvds10KUyN8woXHXPvkVIvY-diYvq87md2s15Bm9YxxBuWVSf_8YaEW8v2FhZl7EWTVwyKVq6JvPhv92kcjI7NdaMeMzJtbC9fkh--SvqQz-xLttrRbn9hFouna2-T03d2qiS8rsY1cO8Gpw_sL6WKeBJPWRfjogNNcYPy8eOQfZ3DLKvtUPAm5dIa8OOCWumS9dxd4yoNH6D7pCh4Y6OSbixvGBG6LmtSSrswprZljKb746mLcr0EfaOI0dmcxv7oU13XHp8m5qQ1k53tC3ubBvHsgDH4zBzq3D-KFRtUcPDidWDeJYD0_Lb7mR39ur_zF5vdlezp2TuUv-_rE99x7LSu5HA56iNj8hd9CG6aTn3sQSD6qot1IP2ekO-uUWxefeoqXfqbXQ5zx1IL24cXiHUPPUJZe1m2xpSTC1ynl5TrUf8Z3FhBZ_qATRYKyfKQeTpL0tMY4odh2SsNG5FuC-RN7KOLb8AQJtg6mw_eFLdPNJgmRx29i_kBIrygLYZFfYK159YsJGjFv3J4oyIEdAd70LkxICKHCPknYjKToSyE1HdiSjlIKBAxojyTkQxBwHFKb97--KHd9taRHmxRu3atetPFp09yU5lHiBxMA-Q2JMHCN3ZBoDquG4fvEBqs9vsqM1O47B54f5F-Sx6pgLMOobygCYBHDkZZ7aBEne2gRKHtoFClxYg1vEwUNzoIBP7eIPgAobZceeh95C_6GM2CLNWgYF9dsIvA67osmM4Sg6OzCwo9wy50HmMslDrYZ6svY2ux7LLPRrHCRl6YWeVmVLjVvh6-T_a9G5Y2-ntumEg-Hu437n4q5nUDRTUdF6XeL3I6yVeL_O6zOsVXld4vcqzYh5fb6YZBt_j63yju7i5Sr_raXxf4zWNV7XlFeMKoM_3Wny_z2t9Xu3zej-5J0yjoOHloZnl9W5yyZd-rYL8AQ-Gx_dzHM9NqGVytTG2PcJz0O1Czwq_c48ZbcD5U1jCA64GX01MjwfcwHkKpDl2PnbdGVfzaQA06gaTaRIkmMNaJaqFoX1YQuBUJrThBo7P1URREcIgXO0xd8rVCqJS3asUK5IslERBqcpihefOACdIe3JFkapFWSpJoiDIT3nuUSgs7FVLVaEkyRVBLovFcgUYsH6gudeiu_Hwivzpv9h_548?type=png)](https://mermaid.live/edit#pako:eNrNWO2O2kYUfZWRo1Stala2AWOQEolg2N0EE2ovJGqpogEP4KyxydjO7uZD6o-qqvqhpk2UqJGqqlLaPkL7u4-SF2gfoXdsY4zBsO2PzZJNxNrn3HPnzMydm3nMjVyTcDVubLsnoymmPjq6MXAQfK5eRW9ffAY_yPDPbMuZxL9ehp8ow5GNPU8lY0TJgw4MAx6NLduuXRFJEZfHvOdT95jUrpRwlYwXvxZOLNOf1sS98vyUH7m2S2tXRiNSAsDYdfyCZz0iNVGcn2Y08Hx-wz1FiYYwloRiOdGQTBlXsxpLBayMFKJkQs4gZztMPA6JJVwSkpAilgVFyA1ZIRCyuD3phxY5iZyJFUxpKJKUQmUpuEmBKFjarhD4lp1WkLCIBZwoKEJZEPMViDJUKmS7Ajn1VycXFKTlGGS5VMJ4y-QOi1XTHG7XGI0nmQXE_iQa5XI5f2ZBPBs7u4H05ke9Q72pNTtHBnrn28YLhhOK51OWloE-GXD__Pz8a4RagTPyLdfBNtLJg8CiZEYc3xtwn0Y09jHhaQhCbX35NAm4r3fv9Qw9ivn9G9TzCF0NwD66-D4AWrqI_voD6a5NCkPsEXMwcDBsRM9DI7CTujYQP8gwpZgqhVwWHs2pC3NGgD3DDp6ESa8yiWPm5NpvHkS5vn6F-mRqjWyyIV0p1mSSMQrUKJlYsCbONmQpRwSZEQ4Itv0p4C3HtEbYd0NDsoxKxKgwhsHyHTiO61tjxgC3N1GUiKIwSt0m1AcOGDe2JgENSRs41YhTZZwWtuyAspHMKYHU1in5vmmdo8i3F78jDVuOTxzsjMi6daVIsMQE08D8yQpp5YhWDg0El12wGfKE2X4Y-3_ORFUjnuDnXyEVe9Ohi6m5nmYx0iuGabqOBYJw3oGkmeJsEgy_ZHd743andbh_iU7L9Z3faO0zX96-_vHvP79DqEvd-7CvUSNcP-fY8QaQPeL74JK3Nz9bYfTgXUDtted1eI69iZV93ujCC7blodDfC5ejy6qAm6ocG21Wb9Y7-7dRvds10KUyN8woXHXPvkVIvY-diYvq87md2s15Bm9YxxBuWVSf_8YaEW8v2FhZl7EWTVwyKVq6JvPhv92kcjI7NdaMeMzJtbC9fkh--SvqQz-xLttrRbn9hFouna2-T03d2qiS8rsY1cO8Gpw_sL6WKeBJPWRfjogNNcYPy8eOQfZ3DLKvtUPAm5dIa8OOCWumS9dxd4yoNH6D7pCh4Y6OSbixvGBG6LmtSSrswprZljKb746mLcr0EfaOI0dmcxv7oU13XHp8m5qQ1k53tC3ubBvHsgDH4zBzq3D-KFRtUcPDidWDeJYD0_Lb7mR39ur_zF5vdlezp2TuUv-_rE99x7LSu5HA56iNj8hd9CG6aTn3sQSD6qot1IP2ekO-uUWxefeoqXfqbXQ5zx1IL24cXiHUPPUJZe1m2xpSTC1ynl5TrUf8Z3FhBZ_qATRYKyfKQeTpL0tMY4odh2SsNG5FuC-RN7KOLb8AQJtg6mw_eFLdPNJgmRx29i_kBIrygLYZFfYK159YsJGjFv3J4oyIEdAd70LkxICKHCPknYjKToSyE1HdiSjlIKBAxojyTkQxBwHFKb97--KHd9taRHmxRu3atetPFp09yU5lHiBxMA-Q2JMHCN3ZBoDquG4fvEBqs9vsqM1O47B54f5F-Sx6pgLMOobygCYBHDkZZ7aBEne2gRKHtoFClxYg1vEwUNzoIBP7eIPgAobZceeh95C_6GM2CLNWgYF9dsIvA67osmM4Sg6OzCwo9wy50HmMslDrYZ6svY2ux7LLPRrHCRl6YWeVmVLjVvh6-T_a9G5Y2-ntumEg-Hu437n4q5nUDRTUdF6XeL3I6yVeL_O6zOsVXld4vcqzYh5fb6YZBt_j63yju7i5Sr_raXxf4zWNV7XlFeMKoM_3Wny_z2t9Xu3zej-5J0yjoOHloZnl9W5yyZd-rYL8AQ-Gx_dzHM9NqGVytTG2PcJz0O1Czwq_c48ZbcD5U1jCA64GX01MjwfcwHkKpDl2PnbdGVfzaQA06gaTaRIkmMNaJaqFoX1YQuBUJrThBo7P1URREcIgXO0xd8rVCqJS3asUK5IslERBqcpihefOACdIe3JFkapFWSpJoiDIT3nuUSgs7FVLVaEkyRVBLovFcgUYsH6gudeiu_Hwivzpv9h_548)

**Link:** https://acortar.link/z3xkZS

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

**Link:** https://acortar.link/Oj3fad

**Description of the Data Model**

The diagram above is the **relational data model (RDS)** for FleetPredict Pro. It shows how persistent data is structured and how entities relate to each other.

- **Core identity and access:** **User** and **UserProfile** form the identity layer. Each user has one profile (1:1). Users create vehicles, are assigned as drivers, and are linked to maintenance tasks (assignee, created_by), documents, comments, work orders, and audit logs.

- **Fleet and telemetry:** **VehicleType** defines categories (e.g. truck, sedan). **Vehicle** belongs to one type and has many **VehicleTelemetry** readings and **VehicleAlert** records. Vehicles also have **ComplianceRequirement** rows (inspections, certifications, etc.). **Playbook** and **Runbook** store SOC procedures and actions by alert type.

- **Maintenance:** **MaintenanceTask** is the central entity: it is tied to a vehicle, an assignee, and a creator. Each task can have many **MaintenanceDocument** attachments and **MaintenanceComment** entries, and optionally one **WorkOrder** (1:1). **MaintenanceTemplate** holds reusable task templates (no direct relation drawn; used when creating tasks).

- **Dashboard and reporting:** **AlertRule** holds global alert thresholds. **AuditLog** records user actions (create, update, delete, login, logout) with user, action, model, object id, and timestamp.

Primary keys and foreign keys are implied by the relationship lines (e.g. `user_id` in UserProfile references User). The model supports role-based access (User.role), vehicle health (alerts and telemetry), maintenance history, and auditability.

## 2. Mockups

### FR6 - Vehicle health indicators
<img width="1920" height="500" alt="Captura desde 2026-03-03 08-26-51" src="https://github.com/user-attachments/assets/7a065e8d-d193-401d-bbed-015fdf8ef5ba" />

### FR9 - Failure prediction engine
<img width="1920" height="500" alt="Captura desde 2026-03-03 08-27-52" src="https://github.com/user-attachments/assets/0194110b-8d75-480b-bf16-546728a70768" />

<img width="1920" height="500" alt="Captura desde 2026-03-09 01-22-26" src="https://github.com/user-attachments/assets/cd8b8918-9c81-4349-9d87-cb4a9385e79a" />

### FR8 - Alert configuration
<img width="1920" height="500" alt="Captura desde 2026-03-03 08-26-02" src="https://github.com/user-attachments/assets/067b4054-9b01-4c14-8fc3-9e31d6e5d133" />

<img width="1920" height="500" alt="Captura desde 2026-03-09 01-10-44" src="https://github.com/user-attachments/assets/d8d78bef-076e-44cd-a2c5-9f8a736784d2" />

### FR7 - Send notifications
<img width="1920" height="500" alt="Captura desde 2026-03-09 00-54-02" src="https://github.com/user-attachments/assets/f0fd6337-658d-4e21-858c-31fdd34abb4e" />

## 3. Repository

### Links
- **Repo:** [https://github.com/JeronimoRestrepo48/FleetPredict](https://github.com/JeronimoRestrepo48/FleetPredict)

### Checklist

| Requirement | Status | Notes |
|-------------|--------|--------|
| GitHub repository with commits from **each team member** | ✅ | Each member must have at least one commit with a descriptive message. |
| **Commit messages** clear and descriptive | ✅ | Avoid generic messages ("fix", "update"); describe what changed. |
| **requirements.txt** with all libraries needed to run the program | ✅ | In `dev/requirements.txt` (includes Django, channels, jinja2, scikit-learn, etc.). |
| **README** with run instructions, commands, and parameters | ✅ | In `dev/README.md`: installation, migrations, environment variables, quick start, credentials. |

### File locations

- **Requirements and execution:** `dev/requirements.txt`, `dev/README.md`
- **Quick start:** from `dev/`: `pip install -r requirements.txt`, `python manage.py migrate`, `python manage.py createsuperuser`, and optionally `./start_all.sh` for server + telemetry simulator.
- **Environment variables:** described in `dev/README.md` (e.g. `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `EMAIL_BACKEND`).

## 4. Video

- **URL video:** [Sprint 2](https://youtu.be/34iUSlx2TO0)

### Block 1: Pitch — [00:01:00] *(1 min)*
**Presenter:** Valentina 

---

**[0:00–0:15] Greeting**

> Hi, we're the FleetPredict Pro team.

---

**[0:15–0:35] Team members**

> We're a five-person team: Paola Vallejo as Product Owner and Lead Dev; Jerónimo Restrepo, Valentina Hidalgo, Juan Esteban Restrepo, and Samuel Granados as developers.

---

**[0:35–0:50] Project name & problem**

> FleetPredict Pro is our predictive maintenance application for fleets. The problem we're tackling: transportation companies lose money to unexpected breakdowns and reactive maintenance. Fleet managers lack a clear view of their vehicles' actual condition.

---

**[0:50–1:00] Solution & where you are / where you want to go**

> Our solution is a web platform that provides per-vehicle health indicators, alerts, failure predictions, and reports. In Sprint 2 we implemented health indicators, notifications, the failure prediction engine, and alert configuration. Next: PDF reports, security improvements, and new features for the upcoming sprint.

---

### Block 2: Requirements explanation — [00:02:00] *(2 min)*
**Presenters:** All members

---

**[0:00–0:30] FR6 – Vehicle health indicators**
*Juan Esteban*

> The first requirement is FR6, vehicle health indicators. Each vehicle shows a green, yellow, or red status based on its maintenance history, telemetry, and alerts. This indicator appears in the vehicle list, detail view, and dashboard, and clicking it shows why it has that status.

---

**[0:30–1:00] FR7 – Send notifications**
*Valentina*

> FR7 is the notification system. It includes an alerts center in the app—for example from the bell icon in the bar—with filters, mark as read, and dismiss. We also send emails for critical or high-priority alerts based on the user's preferences in their profile.

---

**[1:00–1:30] FR9 – Failure prediction engine**
*Jeronimo*

> FR9 is the failure prediction engine. It shows recommendations with vehicle, failure type, confidence level, and estimated time window. The user can review the detail, create maintenance tasks, or dismiss the prediction. The view is under "Failure predictions" and is available to roles with report permissions.

---

**[1:30–2:00] FR8 – Alert configuration**
*Samuel*

> FR8 is alert configuration. Users with permissions can adjust thresholds and rules—for example, days until maintenance, confidence levels—to decide when alerts are triggered. This controls how often and how relevant notifications are.

---

### Block 3: Evidence of compliance — [00:02:00] *(2 min)*
**Presenters:** All or several members (live demo)

---

**[0:00–0:30] FR6 – Demo**
*Juan Esteban* 

> *(Show on screen)*
> - Vehicle list with green/yellow/red health badges.
> - Click on the indicator to show explanation in modal or panel.
> - Dashboard with health summary (counts by color).

---

**[0:30–1:00] FR7 – Demo**
*Jeronimo*

> *(Show on screen)*
> - Bell icon with unread alerts badge.
> - Notifications panel with list, filters, mark read and dismiss.
> - Go to profile and show email and notification type preferences.

---

**[1:00–1:30] FR9 – Demo**
*Jeronimo*

> *(Show on screen)*
> - "Failure predictions" view with table (vehicle, type, confidence, timeframe).
> - Click a row to view detail.
> - Buttons: create maintenance task and dismiss.

---

**[1:30–2:00] FR8 – Demo**
*Samuel*

> *(Show on screen)*
> - Alert rules view (e.g. `/alert-rules/`).
> - Show form or table of configurable thresholds (days, levels, types).
> - Optional: show how a rule change affects alert generation.

---

### Closing — [~0:15]
**Presenter:** Samuel

> That wraps up Sprint 2 for FleetPredict Pro. You can check the code in the repository and follow our progress on the wiki. Thanks for watching.

## 5. Project Management

- **Weeklies:** [Weeklies](https://github.com/JeronimoRestrepo48/FleetPredict/wiki/Weeklies)
- **Retrospectives:** [Retrospectives](https://github.com/JeronimoRestrepo48/FleetPredict/wiki/Retrospectives)

</details>

<details>
<summary>Deliverable 3 - MVP</summary>

## 1. Architecture & Data (Updated – Sprint 3)

### 1.1 Deployment Diagram (Updated)

Updated to include Sprint 3 features: sensor data (FR18), GPS/maps (FR19), route optimizer (FR17), inventory (FR20), supplier management (FR26), and dashboard customization (FR28).

**Updated technologies table:**

| Node / element | Technology | Version / Notes |
|----------------|------------|-----------------|
| Load Balancer | Provider LB (ALB, Cloud LB, etc.) | HTTPS 443, WSS 443, SSL termination |
| Compute | VM or Container (EC2, Cloud Run, etc.) | Python 3.10+, Daphne 4.x |
| Web framework | Django | 5.x |
| WebSockets | Django Channels | 4.x |
| Managed Database | PostgreSQL (RDS, Cloud SQL, Azure DB) | 15.x |
| Managed Redis | ElastiCache, Memorystore, Azure Cache | 6.x |
| Object Storage | S3, Cloud Storage, Blob | media, static, ML models |
| ML / prediction | scikit-learn, joblib | 1.3+ |
| PDF templates | LaTeX (pdflatex), Jinja2 | 3.1+ |
| Maps / tiles | OpenStreetMap via Leaflet.js | 1.9 (CDN) |
| Charts | Chart.js | 4.x (CDN) |

**Deployment diagram:** https://acortar.link/0m8tLs

<img width="1782" height="500" alt="Captura desde 2026-04-29 21-48-38" src="https://github.com/user-attachments/assets/2e4bc393-fa24-4738-8412-793a3b8b0c8f" />

**Data flow summary:**

- **Client → Backend:** HTTPS GET/POST (pages, forms, CRUD for vehicles, maintenance, inventory, routes, sensors). WSS for telemetry. CSV file uploads for sensor data (FR18) and inventory.
- **Backend consumption:** ORM to PostgreSQL for all models including new SensorReading, GPSReading, DrivingPattern, Route, RouteSuggestion, SparePart, StockMovement, Supplier, SupplierPart, DashboardLayout. Redis for channel layers. Object storage for media, ML models.
- **Backend → Client:** HTML rendered pages, WebSocket frames (telemetry), Leaflet.js map tiles from OpenStreetMap (FR19), Chart.js graphs from CDN (FR18, FR19).

---

### 1.2 Component Diagram (Updated)

Updated to include Sprint 3 apps and requirements.

**Component Diagram:** https://acortar.link/OIONKD

<img width="4150" height="700" alt="diagrama_componentes (1)" src="https://github.com/user-attachments/assets/851053e8-eb52-44a1-8919-0865d9e2cd14" />

**Requirement–component mapping (updated):**

| Requirement | Description | App |
|-------------|-------------|-----|
| FR1 | Role-based access control | apps.users |
| FR21 | User profile management | apps.users |
| FR2 | Vehicle registry | apps.vehicles |
| FR6 | Vehicle health indicators | apps.vehicles |
| FR7 | Send notifications | apps.vehicles |
| FR8 | Alert configuration | apps.vehicles / apps.dashboard |
| FR9 | Failure prediction engine | apps.vehicles |
| FR18 | Sensor data integration | apps.vehicles |
| FR19 | GPS and driving data | apps.vehicles |
| FR4 | Maintenance management system | apps.maintenance |
| FR5 | Maintenance history per vehicle | apps.maintenance |
| FR3 | Monitoring dashboard | apps.dashboard |
| FR28 | Dashboard customization | apps.dashboard |
| FR17 | Route optimizer | apps.routes |
| FR20 | Spare parts and inventory | apps.inventory |
| FR26 | Supplier management | apps.inventory |

**Module summary (updated):**

| Module | Description | Dependencies |
|--------|-------------|--------------|
| **apps.users** | Authentication, profiles, roles. | Django auth, sessions |
| **apps.vehicles** | Vehicle registry, types, telemetry, alerts, ML prediction, sensor data (FR18), GPS/driving (FR19). | users, dashboard, scikit-learn, Leaflet.js, Chart.js |
| **apps.maintenance** | Maintenance tasks, templates, work orders, history, documents. | users, vehicles |
| **apps.dashboard** | Dashboards by role, alerts, predictions, alert rules, audit log, custom layouts (FR28). | users, vehicles, maintenance |
| **apps.reports** | PDF reports (LaTeX + Jinja2), trends, costs, comparisons. | users, vehicles, maintenance |
| **apps.routes** | Route planner, route suggestions, route history (FR17). | vehicles |
| **apps.inventory** | Spare parts, stock movements, part usage, suppliers, supplier comparison (FR20, FR26). | maintenance |
| **fleetpredict** | Django config (settings, urls, ASGI/WSGI), context processors. | All apps |

---

### 1.3 Data Model (Updated)

Updated entity-relationship diagram including all Sprint 3 entities.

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
    User ||--o| DashboardLayout : "1:1 layout"
    User ||--o{ Route : "created_by"
    User ||--o{ SparePart : "created_by"
    User ||--o{ StockMovement : "created_by"
    User ||--o{ SupplierReview : "created_by"
    User ||--o{ ReportSchedule : "created_by"
    User ||--o{ ExportJob : "requested_by"

    VehicleType ||--o{ Vehicle : "vehicle_type"
    Vehicle ||--o{ VehicleTelemetry : "telemetry"
    Vehicle ||--o{ VehicleAlert : "alerts"
    Vehicle ||--o{ MaintenanceTask : "maintenance_tasks"
    Vehicle ||--o{ ComplianceRequirement : "compliance"
    Vehicle ||--o{ SensorReading : "sensor_readings"
    Vehicle ||--o{ GPSReading : "gps_readings"
    Vehicle ||--o{ DrivingPattern : "driving_patterns"
    Vehicle ||--o{ Route : "routes"

    MaintenanceTask ||--o{ MaintenanceDocument : "documents"
    MaintenanceTask ||--o{ MaintenanceComment : "comments"
    MaintenanceTask ||--o| WorkOrder : "1:1 work_order"
    MaintenanceTask ||--o{ StockMovement : "stock_movements"
    MaintenanceTask ||--o{ PartUsage : "part_usages"

    Route ||--o{ RouteSuggestion : "suggestions"
    SparePart ||--o{ StockMovement : "movements"
    SparePart ||--o{ PartUsage : "usages"
    SparePart ||--o{ SupplierPart : "supplier_links"
    Supplier ||--o{ SupplierPart : "supplied_parts"
    Supplier ||--o{ SupplierReview : "reviews"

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
        text criticality_reason
        int severity_overridden_by_id
        text severity_override_reason
        datetime severity_overridden_at
        datetime created_at
        datetime read_at
        string suggestion_status
        date suggestion_scheduled_date
        string suggestion_priority
        text suggestion_dismiss_reason
        datetime suggestion_handled_at
    }

    SensorReading {
        int id
        int vehicle_id
        string sensor_type
        decimal value
        datetime timestamp
        string source
    }

    GPSReading {
        int id
        int vehicle_id
        decimal latitude
        decimal longitude
        decimal speed_kmh
        decimal heading
        datetime timestamp
    }

    DrivingPattern {
        int id
        int vehicle_id
        datetime period_start
        datetime period_end
        decimal total_km
        decimal driving_hours
        decimal idle_hours
        decimal avg_speed_kmh
        decimal max_speed_kmh
        int aggressive_events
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

    Route {
        int id
        int vehicle_id
        string origin
        string destination
        string optimization_priority
        string status
        int created_by_id
        datetime created_at
    }

    RouteSuggestion {
        int id
        int route_id
        int alternative_number
        decimal distance_km
        int estimated_time_min
        decimal fuel_cost
        text vehicle_condition_impact
        bool recommended
        bool selected
    }

    SparePart {
        int id
        string name
        string part_number
        string category
        decimal unit_cost
        int reorder_point
        int current_stock
        int created_by_id
    }

    StockMovement {
        int id
        int spare_part_id
        string movement_type
        int quantity
        int maintenance_task_id
        text notes
        int created_by_id
        datetime created_at
    }

    PartUsage {
        int id
        int maintenance_task_id
        int spare_part_id
        int quantity_used
    }

    Supplier {
        int id
        string name
        string contact_name
        string email
        string phone
        text address
        text delivery_terms
        decimal rating
    }

    SupplierReview {
        int id
        int supplier_id
        int created_by_id
        int rating
        text comment
        datetime created_at
    }

    SupplierPart {
        int id
        int supplier_id
        int spare_part_id
        decimal unit_price
        int lead_time_days
    }

    DashboardLayout {
        int id
        int user_id
        json layout
        datetime created_at
        datetime updated_at
    }

    AlertRule {
        int id
        string name
        int value_int
        bool enabled
        datetime created_at
        datetime updated_at
    }

    AlertThreshold {
        int id
        string attribute
        string operator
        float value_float
        string severity
        string description
        bool enabled
        datetime created_at
        datetime updated_at
    }

    AuditLog {
        int id
        int user_id
        string action
        string model_name
        string object_id
        string message
        json old_values
        json new_values
        json metadata
        string ip_address
        datetime created_at
    }

    ReportSchedule {
        int id
        string name
        string report_type
        json filters
        string frequency
        string recipients
        bool enabled
        int created_by_id
        datetime created_at
        datetime updated_at
    }

    ExportJob {
        int id
        int requested_by_id
        string dataset
        string export_format
        json filters
        string status
        int row_count
        string filename
        datetime created_at
        datetime expires_at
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

**Link:** https://acortar.link/kTJGeL
<img width="10482" height="400" alt="mermaid-diagram-2026-04-29-215321" src="https://github.com/user-attachments/assets/67175679-0981-407b-bf44-2aa517835c61" />


**Data model changes for Sprint 3:**

- **SensorReading** (FR18): Per-vehicle sensor readings with type (temperature, vibration, pressure, oil_level, battery_voltage, tire_pressure), value, timestamp, and source (api, csv, manual).
- **GPSReading** (FR19): Vehicle GPS positions with latitude, longitude, speed, heading, and timestamp.
- **DrivingPattern** (FR19): Aggregated driving statistics per vehicle per period: total km, hours, speeds, aggressive events.
- **Route / RouteSuggestion** (FR17): Route planning with origin/destination, optimization priority; each route has multiple suggestions with distance, time, fuel cost, and vehicle health impact.
- **SparePart / StockMovement / PartUsage** (FR20): Spare parts inventory with stock tracking, movements (in/out/adjustment), and linking parts used in maintenance tasks.
- **Supplier / SupplierPart** (FR26): Supplier contact/delivery info; links to spare parts with pricing and lead times for comparison.
- **DashboardLayout** (FR28): Per-user JSON layout storing widget configuration (type, position, size) for customizable dashboards.

## 2. Brand Identity – FleetPredict Pro

### 2.1 Brand Name

**FleetPredict Pro**

A name that directly communicates the product's core purpose:
- **Fleet** — vehicle fleet management
- **Predict** — predictive maintenance powered by ML
- **Pro** — professional-grade, enterprise-ready

---

### 2.2 Slogan

> **"Predict. Protect. Perform."**

Three words that capture the product lifecycle:
1. **Predict** — anticipate failures before they happen using ML and telemetry data
2. **Protect** — safeguard fleet assets, reduce downtime, ensure compliance
3. **Perform** — optimize operations, reduce costs, maximize fleet availability

---

### 2.3 Color Palette

The color palette is designed for a professional, data-driven platform. Each color has a specific semantic role in the UI.

| Color | Hex | CSS Variable | Role |
|-------|-----|-------------|------|
| **Primary Blue** | `#0d6efd` | `--fp-primary` | Actions, links, brand identity, CTAs |
| **Primary Dark** | `#0a58ca` | `--fp-primary-dark` | Hover states, emphasis, gradients |
| **Dark Navy** | `#1a1d29` → `#2d3142` | `--fp-navbar` | Navbar gradient, authority, professionalism |
| **Success Green** | `#198754` | `--fp-success` | Health OK, completed tasks, positive metrics |
| **Warning Amber** | `#ffc107` | `--fp-warning` | Attention needed, expiring items, caution |
| **Danger Red** | `#dc3545` | `--fp-danger` | Critical alerts, urgent issues, overdue |
| **Info Cyan** | `#0dcaf0` | `--fp-info` | Informational alerts, secondary actions |
| **Light Background** | `#f0f2f5` | `--fp-body-bg` | Page background, clean and modern |
| **Dark Text** | `#212529` | `--fp-dark` | Primary text, headings, high contrast |
| **Secondary Gray** | `#6c757d` | `--fp-secondary` | Labels, metadata, subtle text |
| **Card Background** | `#ffffff` | — | Cards, modals, elevated surfaces |

### Color psychology

- **Blue** conveys trust, reliability, and technology — ideal for a data platform
- **Dark navy** projects professionalism and authority
- **Green/amber/red** provide intuitive traffic-light health indicators (FR6)
- **Light gray background** reduces eye strain during extended use

---

### 2.4 Typography

- **Primary font:** Inter (Google Fonts) — clean, modern, optimized for screens
- **Weights used:** 400 (regular), 500 (medium), 600 (semibold), 700 (bold)
- **Font stack:** `"Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`

---

### 2.5 Logo

### Current logo

The current logo is a minimal SVG icon:
- Blue gradient square (`#0d6efd` → `#0a58ca`) with rounded corners
- White line chart (rising trend) — represents predictive analytics
- White circle (data point) — represents a single data insight

Located at: `dev/static/img/logo.svg`

### AI prompt for logo generation

Use this prompt in an AI image generator (Nano Banana, DALL-E, Midjourney, etc.):

> **"Design a modern, minimal corporate logo for 'FleetPredict Pro', a predictive maintenance platform for vehicle fleets. The logo should feature an abstract icon combining a vehicle silhouette (truck or fleet symbol) with a rising predictive analytics line chart or pulse/wave, suggesting data-driven prediction. Use a gradient from #0d6efd (bright blue) to #0a58ca (deep blue) as the primary color. The icon should be clean, geometric, and work well at small sizes (favicon) and large (splash screen). White background, no text in the icon — the wordmark 'FleetPredict Pro' will be placed separately. Professional, tech-forward, trustworthy aesthetic. Flat vector style, suitable for SVG conversion."**

### Logo variations needed

| Variation | Use case |
|-----------|----------|
| Icon only (square) | Favicon, app icon, small badges |
| Icon + wordmark (horizontal) | Navbar, PDF report headers |
| Monochrome white | Dark backgrounds (navbar, emails) |
| Monochrome dark | Light backgrounds (print, documents) |

---

### 2.6 Logo Placement in the Application

The logo will appear in the following screens/interfaces:

| Location | File | Description |
|----------|------|-------------|
| **Favicon** | `templates/base.html` line 9 | Browser tab icon via `<link rel="icon" href="static/img/logo.svg">` |
| **Navbar brand** | `templates/base.html` line 22 | Logo icon (36×36px) + "FleetPredict Pro" text in the top navbar; visible on every page |
| **Login page** | `templates/registration/login.html` | Logo centered above the login form as primary brand anchor |
| **Register page** | `templates/registration/register.html` | Logo centered above the registration form |
| **PDF report header** | `templates/reports/maintenance_report_vehicle.tex.j2` | Logo in the LaTeX header of per-vehicle PDF reports |
| **Fleet PDF report** | `templates/reports/maintenance_report_fleet.tex.j2` | Logo in the LaTeX header of fleet-wide PDF reports |
| **Dashboard** | `templates/dashboard/dashboard.html` | Optional: logo watermark or hero section accent |
| **Password reset email** | `templates/registration/password_reset_email.html` | Logo in the email header for brand continuity |
| **Admin panel** | `admin/` | Django admin site header can be customized to show the logo |
| **Loading states** | `static/css/styles.css` | The spinner animation could incorporate the logo colors/shape |

### Visibility summary

```
┌─────────────────────────────────────────────┐
│  [LOGO] FleetPredict Pro   [Nav items...]   │  ← Every page (navbar)
├─────────────────────────────────────────────┤
│                                             │
│          ┌──────────────┐                   │
│          │    [LOGO]    │                   │  ← Login / Register
│          │   Login form │                   │
│          └──────────────┘                   │
│                                             │
├─────────────────────────────────────────────┤
│  PDF Reports:                               │
│  ┌─────────────────────────────────────┐    │
│  │ [LOGO]  FleetPredict Pro            │    │  ← PDF header
│  │ Vehicle Maintenance Report          │    │
│  │ ─────────────────────────────────── │    │
│  └─────────────────────────────────────┘    │
│                                             │
├─────────────────────────────────────────────┤
│  Browser tab:  [🔷] FleetPredict Pro        │  ← Favicon
└─────────────────────────────────────────────┘
```

---

### 2.7 Brand Guidelines Summary

| Element | Specification |
|---------|---------------|
| **Name** | FleetPredict Pro |
| **Slogan** | "Predict. Protect. Perform." |
| **Primary color** | #0d6efd (Blue) |
| **Secondary color** | #0a58ca (Dark Blue) |
| **Dark accent** | #1a1d29 → #2d3142 (Navy gradient) |
| **Font** | Inter, 400/500/600/700 |
| **Logo style** | Minimal, geometric, gradient blue, flat vector |
| **Tone** | Professional, data-driven, trustworthy |
| **Target audience** | Fleet managers, mechanics, transport companies |

---

### 2.8 Logo

<img width="1408" height="500" alt="Gemini_Generated_Image_tlkxmdtlkxmdtlkx" src="https://github.com/user-attachments/assets/10919436-5492-49fe-bb5c-4c32f92f29b7" />

**Link:** https://acortar.link/UZYIrA


# 3. Video Script (Sprint 3)

> **Link:** https://youtu.be/YtcuRLSrgVc

Script for a **4:00–5:00** minute delivery video, aligned with Sprint 3 requirements and the course format.

## Team on camera

- **Samuel** — Pitch only (opening)
- **Jeronimo**
- **Valentina**
- **Juan Esteban**

## Total duration target

- **04:40** (within 04:00–05:00)

---

## 1) Pitch (Samuel only) — 00:00 to 01:00

**Samuel (on camera + app landing/login in background):**

> Hi — we are the FleetPredict Pro team.  
> Our project tackles a real problem: fleets lose time and money to unexpected breakdowns, poor route planning, and weak spare-parts control.  
> With FleetPredict Pro we aim to stay ahead of those risks using sensor data, GPS, and maintenance history.  
> In Sprint 3 we took the MVP further with six key capabilities: intelligent route optimization, sensor integration, GPS and driving analytics, spare-parts inventory, supplier management, and dashboard customization.  
> Our goal is clear: cut unplanned downtime, improve operational decisions, and deliver a professional product experience — in both the UI and our reports.

---

## 2) Brief explanation of addressed requirements — 01:00 to 02:00

**Juan Esteban (screen share: architecture / README):**

> In this sprint we delivered six functional requirements: FR17, FR18, FR19, FR20, FR26, and FR28.  
> **FR17** is an intelligent route optimizer with suggestions and route selection.  
> **FR18** integrates sensor data for per-vehicle monitoring and analytics.  
> **FR19** adds GPS and driving-pattern data for map visualization and mileage analysis.  
> **FR20** covers spare-parts inventory with stock levels, movements, and low-stock alerts.  
> **FR26** adds supplier management and comparison to support purchasing decisions.  
> **FR28** lets users customize the dashboard with widgets and a configurable layout.

**Valentina (block closing):**

> All of this sits in one web platform, with a consistent FleetPredict Pro brand identity and formal corporate-style PDF reports.

---

## 3) Evidence of compliance with planned iteration requirements — 02:00 to 03:00

**Jeronimo (live demo, module by module):**

> Here is direct evidence in the running application:
>
> 1. **Routes (FR17):** open Route Planner, generate suggestions, and select a route.  
> 2. **Sensors (FR18):** vehicle sensor dashboard, data entry/upload, and indicator views.  
> 3. **GPS & driving (FR19):** GPS map view and driving / mileage analysis.  
> 4. **Inventory (FR20):** spare-parts list, stock adjustment, and low-stock view.  
> 5. **Suppliers (FR26):** supplier CRUD and comparison for procurement.  
> 6. **Customizable dashboard (FR28):** customize screen and saving the layout.

**Jeronimo (brief technical evidence):**

> We also validated quality with health checks and expanded end-to-end tests, including navigation and core Sprint 3 flows — all passing.

---

## 4) Evidence of Product Owner / potential users' perception — 03:00 to 04:00

**Valentina (voice + on-screen notes or quotes):**

> As evidence from our Product Owner and potential users, we highlight four themes:
>
> - **Perceived value:** they stress the benefit of anticipating failures and prioritizing maintenance.  
> - **Usability:** they find module navigation (routes, maintenance, inventory) clear and professional.  
> - **Visual trust:** unified branding (logo, palette, formal PDF reports) strengthens credibility.  
> - **Operational adoption:** inventory + suppliers + a configurable dashboard reduces friction in day-to-day decisions.

**Samuel (short closing for this block):**

> With this feedback, the sprint is validated functionally and shows strong business acceptance for the next iterations.

---

## Closing (optional buffer) — 04:00 to 04:40

**Juan Esteban:**

> In summary, Sprint 3 solidifies FleetPredict Pro as a robust, scalable MVP focused on real fleet operations impact.

**All four on camera (5–8 seconds):**

> Thank you.


</details>

<details>
<summary>Deliverable 4 - MVP + Documentation</summary>

## 1. Project requirements

*List all functional requirements from Deliverable 1 and indicate which were developed and which were not. If new requirements were defined during development, add them to this table. If a requirement was developed, indicate the sprint in which it was implemented (use “Sprint 4” for major enhancements when the same FR was extended across sprints).*

| Requirement identifier | Requirement description | Developed (Yes / No) | Sprint |
|------------------------|-------------------------|----------------------|--------|
| FR1 | Role-based access control: authenticate users, assign roles (Administrator, Fleet Manager, Mechanic, Driver), restrict features and data by role | Yes | Sprint 1 |
| FR2 | Vehicle registry: CRUD and list for fleet vehicles (license plate, VIN, make, model, year, type, status), search/filter | Yes | Sprint 1 |
| FR3 | Monitoring dashboard: consolidated near real-time view (counts, alerts, upcoming maintenance, role-based content) | Yes | Sprint 1 |
| FR4 | Maintenance management: plan, record, and track tasks (schedule, type, assignee, status); supports human decisions, no auto-scheduling | Yes | Sprint 1 |
| FR5 | Maintenance history per vehicle: history, documents, filtering; preserved on soft-delete | Yes | Sprint 1 |
| FR6 | Vehicle health indicator (green/yellow/red) in list, detail, and dashboard | Yes | Sprint 2 |
| FR7 | Alerts and notifications: in-app notification center, email for high/critical alerts, preferences | Yes | Sprint 2 |
| FR8 | Configurable alert thresholds: rules (e.g. maintenance due window, compliance, work orders) and telemetry thresholds | Yes | Sprint 2 |
| FR9 | Failure prediction: recommendations with type, confidence, timeframe; user-facing predictions view | Yes | Sprint 2 |
| FR10 | Criticality for predictions: levels, filtering/sorting, explainable criticality, controlled override with reason and audit | Yes | Sprint 2; Sprint 4 |
| FR11 | Maintenance scheduling support: suggested maintenance; user accepts (with edits), modifies, or dismisses; no automatic scheduling | Yes | Sprint 2; Sprint 4 |
| FR12 | Analysis and reports: standard reports, charts, PDF; filters on analytical views; report schedule metadata | Yes | Sprint 2; Sprint 4 |
| FR13 | Failure trend analysis: trends over time (maintenance trends view, filters) | Yes | Sprint 2 |
| FR14 | Cost and savings reports: cost report view with filters | Yes | Sprint 2 |
| FR15 | Performance comparison between vehicles: comparison report view with filters | Yes | Sprint 2 |
| FR16 | Data export for external analysis: CSV exports; unified Export Center, filters, export history | Yes | Sprint 2; Sprint 4 |
| FR17 | Intelligent route optimizer (suggestions): route planner, alternatives, selection, history | Yes | Sprint 3 |
| FR18 | Sensor data integration: ingest/visualize sensor data per vehicle (manual, CSV, charts) | Yes | Sprint 3 |
| FR19 | GPS and driving data integration: GPS map, driving patterns, mileage analysis | Yes | Sprint 3 |
| FR20 | Spare parts and inventory: stock, movements, low-stock, reorder suggestions | Yes | Sprint 3 |
| FR21 | User profile management: profile, preferences, notification settings, password change | Yes | Sprint 1 |
| FR22 | Vehicle type and category management: types with intervals; admin CRUD | Yes | Sprint 2 |
| FR23 | Maintenance templates: reusable templates and apply on task creation | Yes | Sprint 2 |
| FR24 | Work order management: work orders linked to tasks, list and workflow | Yes | Sprint 2 |
| FR25 | Regulatory compliance tracking: requirements per vehicle, expiration, alerts | Yes | Sprint 2 |
| FR26 | Supplier management: suppliers, parts linkage, comparison for procurement | Yes | Sprint 3 |
| FR27 | Audit log: user actions and events; filters, search, old/new values, CSV export, login/logout | Yes | Sprint 2; Sprint 4 |
| FR28 | Dashboard customization: per-user widget layout (customize/reset) | Yes | Sprint 3 |
| REQ-ADD-01 | Production-like deployment baseline: Docker Compose, PostgreSQL via `DATABASE_URL`, Redis for Channels, `.env.example`, `/healthz/` and `/readyz/`, CI with `check --deploy` | Yes | Sprint 4 |

*Note: “Sprint 2; Sprint 4” means first implemented in Sprint 2 and materially extended in Sprint 4 to match commercial / traceability expectations.*

---

## 2. Architecture diagrams (placeholders — insert images under each title)

*Insert each diagram image (PNG/SVG export) below the corresponding title in the Wiki.*

### 2.1 Deployment diagram

<img width="2568" height="500" alt="despliegue_final" src="https://github.com/user-attachments/assets/69b3e8fa-9864-4e70-b9b9-2f03045d45bc" />

**Link diagrama:** https://acortar.link/YuO5bB

### 2.2 Component diagram

<img width="3690" height="500" alt="componentes_final" src="https://github.com/user-attachments/assets/16f7a645-5079-419a-a156-cba4ab8b09e2" />

**Link diagrama:** https://acortar.link/6GZH44

### 2.3 Data model (entity–relationship) diagram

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
    User ||--o| DashboardLayout : "1:1 layout"
    User ||--o{ Route : "created_by"
    User ||--o{ SparePart : "created_by"
    User ||--o{ StockMovement : "created_by"
    User ||--o{ SupplierReview : "created_by"
    User ||--o{ ReportSchedule : "created_by"
    User ||--o{ ExportJob : "requested_by"

    VehicleType ||--o{ Vehicle : "vehicle_type"
    Vehicle ||--o{ VehicleTelemetry : "telemetry"
    Vehicle ||--o{ VehicleAlert : "alerts"
    Vehicle ||--o{ MaintenanceTask : "maintenance_tasks"
    Vehicle ||--o{ ComplianceRequirement : "compliance"
    Vehicle ||--o{ SensorReading : "sensor_readings"
    Vehicle ||--o{ GPSReading : "gps_readings"
    Vehicle ||--o{ DrivingPattern : "driving_patterns"
    Vehicle ||--o{ Route : "routes"

    MaintenanceTask ||--o{ MaintenanceDocument : "documents"
    MaintenanceTask ||--o{ MaintenanceComment : "comments"
    MaintenanceTask ||--o| WorkOrder : "1:1 work_order"
    MaintenanceTask ||--o{ StockMovement : "stock_movements"
    MaintenanceTask ||--o{ PartUsage : "part_usages"

    Route ||--o{ RouteSuggestion : "suggestions"
    SparePart ||--o{ StockMovement : "movements"
    SparePart ||--o{ PartUsage : "usages"
    SparePart ||--o{ SupplierPart : "supplier_links"
    Supplier ||--o{ SupplierPart : "supplied_parts"
    Supplier ||--o{ SupplierReview : "reviews"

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
        text criticality_reason
        int severity_overridden_by_id
        text severity_override_reason
        datetime severity_overridden_at
        datetime created_at
        datetime read_at
        string suggestion_status
        date suggestion_scheduled_date
        string suggestion_priority
        text suggestion_dismiss_reason
        datetime suggestion_handled_at
    }

    SensorReading {
        int id
        int vehicle_id
        string sensor_type
        decimal value
        datetime timestamp
        string source
    }

    GPSReading {
        int id
        int vehicle_id
        decimal latitude
        decimal longitude
        decimal speed_kmh
        decimal heading
        datetime timestamp
    }

    DrivingPattern {
        int id
        int vehicle_id
        datetime period_start
        datetime period_end
        decimal total_km
        decimal driving_hours
        decimal idle_hours
        decimal avg_speed_kmh
        decimal max_speed_kmh
        int aggressive_events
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

    Route {
        int id
        int vehicle_id
        string origin
        string destination
        string optimization_priority
        string status
        int created_by_id
        datetime created_at
    }

    RouteSuggestion {
        int id
        int route_id
        int alternative_number
        decimal distance_km
        int estimated_time_min
        decimal fuel_cost
        text vehicle_condition_impact
        bool recommended
        bool selected
    }

    SparePart {
        int id
        string name
        string part_number
        string category
        decimal unit_cost
        int reorder_point
        int current_stock
        int created_by_id
    }

    StockMovement {
        int id
        int spare_part_id
        string movement_type
        int quantity
        int maintenance_task_id
        text notes
        int created_by_id
        datetime created_at
    }

    PartUsage {
        int id
        int maintenance_task_id
        int spare_part_id
        int quantity_used
    }

    Supplier {
        int id
        string name
        string contact_name
        string email
        string phone
        text address
        text delivery_terms
        decimal rating
    }

    SupplierReview {
        int id
        int supplier_id
        int created_by_id
        int rating
        text comment
        datetime created_at
    }

    SupplierPart {
        int id
        int supplier_id
        int spare_part_id
        decimal unit_price
        int lead_time_days
    }

    DashboardLayout {
        int id
        int user_id
        json layout
        datetime created_at
        datetime updated_at
    }

    AlertRule {
        int id
        string name
        int value_int
        bool enabled
        datetime created_at
        datetime updated_at
    }

    AlertThreshold {
        int id
        string attribute
        string operator
        float value_float
        string severity
        string description
        bool enabled
        datetime created_at
        datetime updated_at
    }

    AuditLog {
        int id
        int user_id
        string action
        string model_name
        string object_id
        string message
        json old_values
        json new_values
        json metadata
        string ip_address
        datetime created_at
    }

    ReportSchedule {
        int id
        string name
        string report_type
        json filters
        string frequency
        string recipients
        bool enabled
        int created_by_id
        datetime created_at
        datetime updated_at
    }

    ExportJob {
        int id
        int requested_by_id
        string dataset
        string export_format
        json filters
        string status
        int row_count
        string filename
        datetime created_at
        datetime expires_at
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
<img width="12670" height="400" alt="mermaid-diagram-2026-04-30-200307" src="https://github.com/user-attachments/assets/8a9b3187-c3da-4218-a940-db2c1772d6b6" />

**Link diagrama:** https://acortar.link/JJ1blT

---

## 3. Usability analysis

*Usability analysis of the solution. Capture information from two or three users interacting with the system and complete the table below.*

| Comment / observation | Possible improvement action | Improvement implemented (Yes / No) |
|----------------------|------------------------------|-----------------------------------|
| User A (Fleet Manager): many high/critical alerts on the SOC dashboard require long scrolling to triage. | Add filters (time range, vehicle, severity, text search) and compact grouping for the alert stream. | Yes |
| User B (Mechanic): assigning a star rating when creating a supplier feels premature before any delivery experience. | Remove rating from supplier creation; capture star rating and comment on supplier detail after delivery / interaction. | Yes |
| User C (Driver): GPS track on the vehicle map looked sparse or empty before demo data existed. | Seed demo GPS and driving-pattern data per vehicle; improve map styling and precision of displayed points. | Yes |
| User A: failure predictions showed severity but not always *why* it was critical. | Add “Why” / criticality explanation text, optional sort by criticality, and controlled override with mandatory reason + audit. | Yes |
| User B: accepting a suggested maintenance task created a generic task without adjusting dates or title. | Allow editing title, scheduled date, priority, and description before accept; optional dismiss reason; audit key actions. | Yes |
| User C: audit log was hard to review for a specific change or user. | Add filters (user, search, date range), show old/new values, and export filtered results to CSV. | Yes |
| User A: exporting data required navigating different CSV endpoints per module. | Provide a single Export Center with dataset picker, shared filters, and export job history. | Yes |

---

## 4. Video defense script (Sprint 4)

> **Video Link:** https://youtu.be/P_JJN6RG3XA
Script for a **04:00–05:00** minute video, aligned with the course format (pitch, requirements, evidence, PO/user perception).

### On-camera team

- **Jeronimo** — **pitch** only (opening).  
- **Samuel**, **Valentina**, **Juan Esteban** — remaining blocks (may rotate screen share / voice-over).

### Target duration

- **04:40** (within 04:00–05:00).

---

#### Block 1 — Pitch (Jeronimo only) — 00:00 to 01:00

**Jeronimo (on camera; background: FleetPredict Pro landing or login):**

> Hi — we are the **FleetPredict Pro** team.  
> Our product helps fleets reduce unplanned downtime and make better decisions with unified data: vehicles, telemetry, maintenance, and inventory.  
> In **Sprint 4** we closed the loop toward a product **ready for serious deployment**: explainable, governed criticality in predictions, actionable maintenance suggestions, commercial analysis and exports, and an **audit trail** that backs every sensitive decision.  
> We also hardened the technical foundation: PostgreSQL, Redis, Docker, and health checks so operations are not tied to a single development laptop.

---

#### Block 2 — Requirements covered in Sprint 4 — 01:00 to 02:00

**Samuel (screen share: `Sprint 4/README.md` or Wiki table):**

> In this iteration we delivered five functional requirements: **FR10, FR11, FR12, FR16, and FR27**.  
> **FR10** improves failure prediction with criticality explanation, sorting, and a **controlled** override with a reason.  
> **FR11** turns suggestions into human actions: accept with adjustable fields or dismiss with justification.  
> **FR12** strengthens analytical reports with **filters** and persists **schedule** metadata for reports.  
> **FR16** centralizes export in an **Export Center** with history.  
> **FR27** strengthens the audit log with previous and new values, filters, and CSV export.

**Valentina (block closing):**

> Visually everything stays on the FleetPredict Pro line: same navigation, clear tables, and forms that guide users through critical decisions.

---

#### Block 3 — Compliance evidence (live demo) — 02:00 to 03:00

**Juan Esteban (guided demo in the running app, authenticated as a role with appropriate permissions):**

> Direct evidence in the running application:  
> 1. **FR10 — Predictions:** show sort by criticality, the “Why” column, and an override with a reason; confirm it is traceable.  
> 2. **FR11 — Suggestions:** open suggestions, expand acceptance, and edit title/date/priority before creating the task; show dismiss with a reason.  
> 3. **FR12 — Reports:** apply filters on trends or cost; create a report schedule entry.  
> 4. **FR16 — Export Center:** generate a CSV (e.g. maintenance or audit) and show the history entry.  
> 5. **FR27 — Audit:** filter by user or dates; expand old/new values; download CSV.

**Jerónimo (10–20 s — technical evidence):**

> In parallel we validated `check`, tests, and the CI pipeline with PostgreSQL, Redis, and `check --deploy`; in Docker we brought up web + database + Redis and tested `/healthz/` and `/readyz/`.

---

#### Block 4 — Product Owner / user perception — 03:00 to 04:00

**Valentina (on-screen notes or short quotes):**

> From our Product Owner and pilot users we highlight:  
> - **Trust:** being able to **explain and govern** severity reduces the “black box” feeling.  
> - **Operations:** **editable** suggestions avoid generic tasks that must be reworked later.  
> - **Compliance:** audit with **diff** and export supports internal or academic reviews.  
> - **Perceived scalability:** Docker and environment variables tell a clear story that “this can leave localhost.”

**Samuel (block closing, 15–20 s):**

> So Sprint 4 does not only add screens: it adds **data governance** and **production readiness**, which was the goal of the deliverable.

---

#### Closing — 04:00 to 04:40

**Juan Esteban:**

> In summary: FleetPredict Pro now has decision traceability, professional export, and a deployable base consistent with the rest of the MVP.

**All four on camera (5–8 s):**

> Thank you.

</details>