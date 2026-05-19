# Weekly 1 - 22 Jan

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Paola** | Defined team roles and responsibilities; Led initial project planning and scope definition | None | Create Product Vision Board structure; Define target groups and needs |
| **Jerónimo** | Drafted product vision and project definition; Researched predictive maintenance solutions | None | Research technologies; Define functional characteristics for Vision Board |
| **Valentina** | Researched market needs for fleet management systems; Identified pain points in current solutions | None | Document user needs and business goals; Assist with Vision Board content |
| **Juan Esteban** | Analyzed competitor solutions; Gathered requirements from potential users | None | Define product features list; Contribute to functional characteristics |
| **Samuel** | Defined documentation standards for the project; Researched Vision Board frameworks (e.g. Roman Pichler) | None | Organize Sprint 0 deliverables; Support Vision Board completion |

# Weekly 2 - 29 Jan

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Paola** | Checked Product Vision Board with 24 functional characteristics; Led prioritization of 28 requirements using MoSCoW | Professor feedback required adjustments to Vision Board structure | Create requirements specification document; Define acceptance criteria |
| **Jerónimo** | Documented target groups and product features; Contributed to prioritization; Set up project repository; Created backlog | Needed to adjust Vision Board to follow Roman Pichler's template | Requirements specification (FR1–FR28); Start backend development |
| **Valentina** | Defined user needs; Documented technology stack; Contributed to backlog; Helped set up wiki | None | Requirements specification; Document API and architecture in wiki |
| **Juan Esteban** | Created needs analysis; Defined 28 functional requirements; Participated in prioritization; Contributed to wiki content | Scaling from 20 to 28 requirements required additional planning | Detail specification per requirement; Support backlog refinement |
| **Samuel** | Translated documentation to English; Organized Sprint 0 deliverables; Created project wiki; Populated backlog | None | Keep wiki updated; Support requirements specification; Prepare development environment |

# Weekly 3 - 5 Feb

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Paola** | Led Sprint 1 development planning; Defined acceptance criteria for FR1–FR5 and FR21 | None | Review and test implemented features; Coordinate Sprint 2 planning |
| **Jerónimo** | Implemented Django monolithic MVT application; Set up session-based auth (FR1), user profiles (FR21); Migrated from REST API + React to HTML templates + Bootstrap 5 | Configuring monolithic Django structure; template rendering and forms | Complete vehicles module (FR2); Support maintenance and dashboard development |
| **Valentina** | Learned Django templates and Bootstrap 5; Implemented auth templates (login, register, profile); Contributed to base layout and navigation | Template structure and form validation | Implement vehicle registry templates (FR2); Dashboard components (FR3) |
| **Juan Esteban** | Implemented maintenance app (FR4, FR5); Set up MVT views, forms, and templates for tasks and history; Learned Django ORM and class-based views | Understanding maintenance task workflow and permissions | Support maintenance UI; Document routes; Integration testing |
| **Samuel** | Implemented monitoring dashboard (FR3); Set up template layout with Bootstrap cards and tables; Learned Django TemplateView and context | Connecting dashboard to models; understanding role-based views | Refine dashboard metrics; Support Sprint 2 preparation; Bug fixes; Template accessibility improvements |

# Weekly 4 - Feb 12

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Paola** | Coordinated Sprint 2 scope; Reviewed acceptance criteria for FR6, FR7, FR9 and reportes; Validated user flows for alertas and predicción | None | Demo preparation; Sprint review; Prioritize backlog for next sprint |
| **Jerónimo** | Implemented FR6 (health status: get_health_status(), badges in list/detail/dashboard); FR9 (timeframe on VehicleAlert, patterns, PredictionsView, URL and nav); FR7 (AlertsView, nav badge, email on alert creation, notifications module); Seed maintenance command; Reports app (LaTeX templates, PDF generation, escape, download views); Tests (vehicles, maintenance, dashboard, users); Security hardening in settings and README | pdflatex required for PDF generation; consumer tests skipped when channels not installed | Refinements and bug fixes; Support demo; Documentation updates |
| **Valentina** | Implemented dashboard alerts and predictions templates; Contributed to base nav (Alertas, Predicción de fallas, Reportes); Styled badges and tables for alerts/predictions views | Template consistency with existing design system | UI polish; Accessibility check on new views; User testing support |
| **Juan Esteban** | Implemented maintenance seed command (seed_maintenance_tasks with --clear); Verified report PDF context and vehicle/flota views; Contributed to tests for maintenance models and views | None | Validate report generation in different environments |
| **Samuel** | Documented routes and credentials in README; Updated project structure and Sprint 2 requirements table; Security and LaTeX/email sections in README | None | Keep Weeklies and wiki in sync; Final README review; Handoff notes |

# Weekly 5 - Feb 19

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Paola** | Led Sprint 1 demo; Facilitated retrospective; Prioritized backlog for Sprint 2 | None | Define Sprint 2 scope and acceptance criteria; Coordinate assignment of new requirements |
| **Jerónimo** | Supported demo and refinements; Bug fixes from Sprint 1; Documentation updates | None | Start Sprint 2 development; Implement next prioritized requirements; Optional: rate limit on report downloads |
| **Valentina** | UI polish and accessibility check on alerts/predictions/reports views; User testing support for demo | None | New Sprint 2 UI components; Consistency and accessibility in new features |
| **Juan Esteban** | Integration tests; Validated report generation in different environments; Demo support | None | Sprint 2 backend tasks; Integration tests for new modules |
| **Samuel** | Kept Weeklies and wiki in sync; Final README review; Handoff notes and documentation | None | Update wiki with Sprint 2 scope; Support Sprint 2 setup; Optional: WeasyPrint fallback documentation |

# Weekly 6 - Feb 26

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Paola** | Coordinated Sprint 2 scope and acceptance criteria; Led alignment between code and Deliverable 2 template | None | Review architecture and mockups docs; Support video script; Sprint 2 demo prep |
| **Jerónimo** | Sprint 2 folder and Deliverable 2 docs: Architecture & Data (Deployment, Component, ER in Mermaid), Mockups (Mermaid + HTML wireframes FR6/FR7/FR9), Repository checklist, Video/PM templates; Recommendations applied (jinja2, .gitignore, ML in static, DB out of Git, GitHub Flow, User(s) in requirements) | Mermaid erDiagram syntax (PK/FK/UK in attributes) fixed for GitHub render | Finish any pending Sprint 2 features; Support video recording; Wiki content draft |
| **Valentina** | UI for health indicators, alerts, and predictions; Contributed to design consistency in new views | None | Polish mockups/wireframes if needed; Accessibility check; User testing for Sprint 2 flows |
| **Juan Esteban** | Integration tests and report generation validation; Backend support for Sprint 2 features | None | Tests for new Sprint 2 flows; Support video evidence (demo steps); Environment checks |
| **Samuel** | README and wiki updates; Sprint 2 requirements table and documentation structure | None | Consolidate Sprint 2 docs for Wiki; Support retrospective; Handoff and checklist (03-Repository) |

# Weekly 7 - March 5

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Paola** | Reviewed architecture and mockups; Supported video script and structure | None | Final review of Wiki entry; Lead Deliverable 2 submission; Sprint 3 planning |
| **Jerónimo** | Completed Sprint 2 docs and diagram fixes; Supported video and Wiki content | None | Video recording support; Wiki copy/edit; Sprint 2 retrospective participation |
| **Valentina** | UI polish and accessibility on Sprint 2 views; Mockup/wireframe alignment with app | None | Appear in video (evidence or pitch); Support Wiki formatting; Demo flow check |
| **Juan Esteban** | Tests and demo evidence steps; Environment validation for reports and predictions | None | Video evidence segment; Repository checklist verification (commits, README); Sprint 3 prep |
| **Samuel** | Consolidated Sprint 2 docs for Wiki; Repository checklist and project management templates | None | Publish Wiki entry from Sprint 2 markdown; Retrospective notes; Update Weeklies and wiki index |

# Weekly 8 - March 12

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Jerónimo** | Implemented unified startup scripts for Windows (`start_all.ps1` and `start_all.bat`) mirroring `start_all.sh`; documented cross-platform usage in `dev/README.md`; extended the `AlertRule` model with new business rules (compliance window and work orders) and wired the dashboard compliance banner to a configurable threshold; updated the “Alert rules” UI to display and edit these rules | Still need to refine rule naming and copy so they are clear for non-technical users; exact alert behavior for work orders and reports is pending definition | Implement alert logic for work orders and, if needed, reports using the new rules; add tests and update business documentation |
| **Valentina** | Reviewed visual consistency of the “Alert rules” page and navigation to “Telemetry thresholds”; validated that the new rule descriptions are understandable from a UX perspective | Ensure copy stays consistent across English labels and the rest of the dashboard | Iterate on copy/microcopy for the new rules and support any visual tweaks once work-order alerts are wired |
| **Juan Esteban** | Analyzed the impact of new rules on maintenance, compliance, and work orders (existing models and views); reviewed dashboard queries to ensure they remain efficient with configurable windows | No critical issues; coordination required to avoid duplicating logic across pattern services, dashboard, and future alert jobs | Design/implement services that derive alerts from work orders using the new rules; help with regression tests around maintenance/compliance |
| **Samuel** | Kept Weeklies and documentation aligned with Sprint 3 changes (Windows scripts, new alert rules); reviewed `03-Repository` to ensure cross-platform run instructions are clear | None; waiting to incorporate any Deliverable 2 feedback related to run documentation | Update Wiki and project-management docs with the new alert rules section (compliance/WO) and the Windows/Linux startup flow |

# Weekly 9 - March 19

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Jerónimo** | Implemented `apps.routes` (route planner, suggestions, history); extended `apps.vehicles` with sensor dashboards, CSV import/export, GPS map (Leaflet), driving analysis, mileage report; added `apps.inventory` (spare parts, stock movements, suppliers, reorder, CSV export); `DashboardLayout` model and customize/reset views | Coordinate URL namespaces and nav links across new apps; Leaflet/OSM tile usage in dev | Wire dashboard widgets to saved layouts; PDF/report context for new KPIs if needed; tests for new views |
| **Valentina** | Templates and Bootstrap styling for routes planner, inventory lists/detail, supplier screens; consistent navbar entries (Fleet → Route planner; Maintenance → Spare parts, Suppliers); vehicle detail buttons for Sensors, GPS, Driving, Mileage | Long forms on planner/inventory — keep mobile-friendly | Polish Sprint 3 screens; accessibility pass; support brand colors on new cards |
| **Juan Esteban** | Backend support for inventory CRUD, stock adjust, low-stock and reorder views; supplier comparison logic; seed data checks for demo vehicles | None | Regression tests on maintenance + inventory cross-links; help validate CSV flows |
| **Samuel** | Updated `dev/README.md` with Sprint 3 routes table; Weeklies sync; wiki outline for Sprint 3 folder | None | Draft Sprint 3 architecture wiki section; coordinate video storyboard with team |

# Weekly 10 - March 26

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Jerónimo** | Corporate-style LaTeX PDF templates (letterhead, logo, colored status); `pdf_utils` logo copy into temp build dir; fixed static serving for Daphne/ASGI (`staticfiles_urlpatterns`); `STATIC_URL`/`MEDIA_URL` leading slashes; `favicon.ico` from logo; moved `start_all.*` to `dev/scripts/` with path fixes and HTTP readiness (2xx/3xx); expanded Playwright E2E (auth, navigation, Sprint 3 routes) | Playwright browser install on some OS needs `npx playwright install` without sudo | Final smoke tests; any last-minute bugfix before demo |
| **Valentina** | Login/register and base template logo placement; `.fp-logo` CSS; consistency with `02-Brand-Identity.md` | Favicon cache in browsers | Visual QA on Windows and Linux; support video B-roll |
| **Juan Esteban** | Unit tests green; helped E2E login user (`create_e2e_user`); verified inventory and routes URLs in test runs | None | Demo script walkthrough; backup DB or seed for video |
| **Samuel** | `scripts/README.md`; `.gitignore` cleanup (`playwright-report/`, `media/models/`); untracked generated ML artifacts from Git index | None | Publish Week 10–11 to wiki; ensure README links to `scripts/README.md` |

# Weekly 11 - April 9

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Jerónimo** | Technical demo segments (routes, sensors, GPS, inventory, dashboard customize); screen capture checklist; supported English video script | None | Post-mortem notes; archive branch or tag for Sprint 3 release |
| **Valentina** | Perception/stakeholder segment; UI evidence in recording; accessibility statement for wiki if needed | None | Update wiki with screenshots from video if allowed |
| **Juan Esteban** | Evidence walkthrough in video; repository checklist (commits, README, tests) | None | Document known limitations and future work for next iteration |
| **Samuel** | Published Weeklies through Week 11; wiki index for Sprint 3 + video link; consolidated retrospective bullets | None | Close Weeklies for the term; hand documentation to PO |

# Weekly 12 - April 16

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Jerónimo** | Implemented Sprint 3 hardening plan: FR19 telemetry consistency improvements, security/authorization tightening, health endpoints, CI baseline, and UX enhancements from evaluation feedback | Local Playwright environment showed instability in one run; required fallback verification with Django tests/checks | Final smoke pass, fix any remaining UX pain points, and prepare handoff notes |
| **Valentina** | Reviewed usability principles and coordinated UI/UX improvements (clearer navigation cues, error prevention/recovery visibility, help center content and guidance flows) | Need stronger evidence clips for “control/freedom”, “error prevention”, and “help/documentation” in final demo | Capture UI evidence (screenshots/video snippets) mapped to each usability principle |
| **Juan Esteban** | Validated functional behavior after hardening (routes/inventory permissions, FR19 data views, stock update behavior, dashboard access) and supported regression checks | No blocking functional issues; some improvements depend on stable E2E environment | Assist with final verification matrix and known-limitations section |
| **Samuel** | Updated weekly/reporting artifacts and synchronized deliverable documentation; supported closure messaging and retrospective inputs | None | Consolidate Week 12 + retrospective D3 and ensure consistency across docs/wiki |

# Weekly 13 - April 23

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Jerónimo** | Implemented FR10 (criticality reason, sort, override + audit), FR11 (editable accept, dismiss reason, audits), FR27 extensions (`old_values`/`new_values`/`metadata`, filters, CSV export, login/logout signals); wired URLs and templates | Template colspan and `user=None` edge cases in audit list required small fixes | Support FR12/FR16 in reports app; Docker/health/CI verification |
| **Valentina** | UI for predictions “Why” column, override panel, suggested-maintenance forms, audit log “Changes” column and export button; CSS helpers (`fp-code-diff`, panels) | Keeping dense tables readable on small screens | Final UI pass on reports filter forms and export center tables |
| **Juan Esteban** | Model migrations review for `VehicleAlert` and `AuditLog`; regression checks on maintenance task creation from suggestions; export CSV smoke tests | Export vehicle filter edge case (`ValueError`) fixed in code review | Help validate `ReportSchedule` / `ExportJob` flows end-to-end |
| **Samuel** | Drafted `Sprint 4/README.md` and commercial architecture doc; synced `dev/README.md` routes (override, audit export, schedules, export center); prepared Deliverable 4 wiki outline | None | Publish single-page wiki deliverable; align video script with PO |

# Weekly 14 - April 30

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Jerónimo** | Ran `check`, `check --deploy`, tests, and Docker/health smoke; fixed any last regressions (staticfiles manifest in tests, export filters) | Playwright timing in shared CI — mitigated with documented local run | Support video screen capture (predictions, suggestions, export center, audit) |
| **Valentina** | Captured UI evidence for wiki section 2 (image placeholders filled); perception quotes for video block 4 | None | Appear on camera for perception segment; proofread wiki English |
| **Juan Esteban** | Repository checklist: migrations committed, no secrets, README env table complete | None | Evidence walkthrough in video; confirm seed users for demo |
| **Samuel** | Completed `Weeklies/README.md` through **Week 14**; consolidated `Sprint 4/ST0251-2026-1-Deliverable4.md` (sections 1–4: intro, image titles only, full solution, video script) | None | Upload video URL to wiki; Sprint 4 retrospective bullets if required |

# Weekly 15 - May 7

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Jerónimo** | Added `Organization` model and `User.organization` FK; constraint for a single Fleet Manager per organization; `can_manage_platform()` vs org-team helpers; scoped `Vehicle`, `VehicleType`, `AlertThreshold`, `AuditLog`, inventory (`SparePart`, `Supplier`) with migrations and `users.0002_tenancy_backfill`; `vehicles_queryset_for_user` and visibility helpers; filtered views across apps | Legacy SQLite DBs with `InconsistentMigrationHistory` (admin before users) may need reset or manual fix in some clones | Wire any remaining edge views; support WebSocket and seed alignment in Week 16 |
| **Valentina** | Reviewed registration and “Team” navigation for role clarity (FM vs superuser); feedback on invite email/set-password flow labels | None | Polish templates for org registration and team list once copy is frozen |
| **Juan Esteban** | Regression pass on vehicle and maintenance URLs after org filter; helped verify fixtures in dashboard/vehicles/routes tests with `organization` set | None | Assist with consumer/seed test updates if needed |
| **Samuel** | Drafted short doc note on migration order and backfill; synced `dev/README` or wiki outline for “organizations” if present | None | Publish Week 15–16 weeklies; link tenancy section from README |

# Weekly 16 - May 14

| Member | 1. Work completed last week | 2. Issues / blockers? | 3. Plan for this week |
|--------|---------------------------|----------------------|----------------------|
| **Jerónimo** | Implemented org team list and invite + set-password views and URLs; `TelemetryIngestConsumer`: `_get_vehicle(..., organization_id=...)`, ambiguous plate/VIN without tenant returns no match; `_user_can_subscribe_vehicle` uses `vehicles_queryset_for_user`; `seed_simulated_fleet` under org slug `simulated-fleet` (FM + drivers + types/vehicles); `--organization` on `seed_gps_readings`, `seed_driving_patterns`, `build_ml_dataset` | Ambiguous global plate lookup intentionally fails until `organization_id` or `vehicle_id` is sent | Tag release or branch for “multi-tenant MVP”; optional i18n pass for new strings |
| **Valentina** | Verified `templates/users/org_team_*` and invite set-password styling against base layout; nav consistency for FM vs driver | None | Screenshot evidence for wiki/weeklies if required |
| **Juan Esteban** | Extended `test_consumers` (org fixtures, ambiguous plate, scoped lookup); full `manage.py test` green (77 tests) | None | Known-limitations note for telemetry clients (always send `organization_id` with plate in multi-tenant DBs) |
| **Samuel** | Completed `Weeklies/README.md` through **Week 16**; summarized QA (`check`, `migrate`, full test suite) | None | Archive weeklies in wiki index; handoff for deployment hardening |