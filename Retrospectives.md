# Retrospective — Deliverable 1 (D1)

## Continue (good practices)

- Weekly meeting + short daily check-in (Yesterday / Today / Blockers) in one place.
- Keep scope lean and use simple priority tags (MoSCoW).
- Make small, focused changes and ask a teammate to review.
- Link each change to its requirement.
- Keep open, respectful communication with stakeholders.

---

## Start (improvements)

- One tracker in the wiki: requirement → owner → due date → status.
- For every requirement, write a simple "done" checklist (what the user will see working).
- Add a mapping table: requirement ↔ task ↔ wiki page ↔ screen.
- Block a weekly hour to put changes together as a team.
- Share early drafts and confirm expectations before building.
- Announce risks early (delays, doubts, dependencies).
- Short Friday demo (2–3 minutes) to show progress.

---

## Stop (bottlenecks)

- Starting work without a clear requirement or "done" checklist.
- Ignoring dependencies or delaying items others need.
- Skipping due dates or status updates.
- Leaving tasks for the last minute or sending huge changes at once.
- Adding out-of-scope ideas to the active week.

# Retrospective — Deliverable 2 (D2)

## Continue (good practices)

- **Documentation as code:** Using Mermaid for diagrams (Architecture & Data, Mockups) and HTML for wireframes allows versioning, PR review, and rendering on GitHub without depending on external tools.
- **Checklist per section:** Having 01–05 aligned with the assignment (Architecture, Mockups, Repository, Video, Project management) makes it easier not to miss items and to copy into the Wiki in order.
- **Requirements with user/role:** Keeping the "Usuario(s)" / "User(s)" column in the backlog and in Deliverable1 helps test each requirement with the correct user type (Fleet Manager, Mechanic, Driver, Administrator).
- **Clean repo:** Correct .gitignore (DB, media, venv), dependencies in requirements.txt (incl. jinja2), and ML in `static/models/` avoid uploading sensitive data and keep the project reproducible.
- **Branch flow (GitHub Flow):** Documenting and using feature branches (`feat/...`) with merge to main when ready improves collaboration and history.

---

## Start (improvements)

- **Publish to the Wiki in good time:** Do not leave copying to the Wiki for the last day; use the Sprint 2 .md files as the single source and set aside a session to paste and adjust formatting in the Wiki.
- **Video with script and timing:** Write a script (pitch 1 min, explanation 2 min, evidence 2 min) and rehearse to meet the 4–5 min length and ensure everyone appears.
- **Commits per member from the start:** Check each week that each member has at least one commit with a descriptive message; use 03-Repository as a checklist before submitting.
- **Link diagrams/mockups in the Wiki:** If you export PNG/SVG from Mermaid Live or upload screenshots of the HTML wireframes, link them in the Wiki entry so the deliverable is self-contained.
- **Retrospective right after the deliverable:** Run the D2 retrospective in the same week as submission to capture what worked and what did not (documentation as code, video, Wiki) and apply it to the next deliverable.

---

## Stop (bottlenecks)

- **Leaving diagrams "for draw.io" with no fallback:** If the assignment requires diagrams and an external tool is not used in time, having diagrams in Mermaid avoids last-minute blocks.
- **Video without structure:** Recording without a script or timing often leads to wrong length or missing blocks (pitch, explanation, evidence); avoid recording off the cuff without a checklist.
- **Empty or incomplete Wiki:** The assignment asks for a GitHub Wiki entry (not attachments); do not replace it with "it's in the repo" without copying the content to the Wiki.
- **Ignoring the repository checklist:** Not verifying commits per member, requirements.txt, and README before submitting can cost points; use 03-Repository.md as a checklist.
- **PK/FK/UK attributes in Mermaid erDiagram:** In entity blocks use only `type name`; relationships already define links; avoid suffixes that break the parser on GitHub.

# Retrospective — Deliverable 3 (D3)

## Continue (good practices)

- **Feature + evidence pairing:** Building each FR together with visible demo evidence (route planner, sensors, GPS/driving, inventory, suppliers, customizable dashboard) made validation easier.
- **Documentation-first delivery:** Keeping `Sprint 3/` organized (architecture, brand identity, video script) reduced last-minute confusion during submission.
- **Iterative quality checks:** Running `manage.py check`, unit tests, and E2E in cycles helped catch regressions early.
- **Cross-role collaboration:** Technical implementation, UX polish, and documentation progressed in parallel, improving throughput.
- **Fast incident recovery:** After accidental rollback/undo scenarios, recovery was possible thanks to clear file structure and incremental reconstruction.

---

## Start (improvements)

- **Usability criteria traceability:** Maintain a table mapping Nielsen-style usability principles to concrete UI evidence (screen/path + expected behavior) from the beginning of each sprint.
- **Stable E2E profile per environment:** Define one deterministic local/CI E2E profile (browser install, seed data, env vars) and add troubleshooting notes in the repo.
- **Single source for “demo data”:** Keep telemetry, GPS, and driving examples aligned through one pipeline to avoid empty views during demos.
- **Submission checklist automation:** Add a pre-submit checklist script (tests, docs existence, links sanity) to reduce manual misses.
- **Risk register per sprint:** Track blockers (infra, dependency, documentation, video) with owner and mitigation actions weekly.

---

## Stop (bottlenecks)

- **Relying on “not shown in video” assumptions:** If a capability is not explicitly visible, evaluators score it as missing. Do not leave core UX principles implied.
- **Leaving UX evidence to the end:** Usability proof should be captured while features are implemented, not only at final recording time.
- **Using disconnected demo data flows:** Separate mock/seeding paths can create inconsistent behavior between screens.
- **Large end-of-sprint integration jumps:** Merging many cross-module changes at once increases regression/debugging time.
- **Documentation lag behind implementation:** Avoid waiting until closure week to align Weeklies/Wiki/retrospective content.
