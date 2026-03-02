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

**Sprint 2 – Solution design + Functionality preview**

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

