# Project Pulse implementation plan

## Goal

Build a lightweight, polished static dashboard that helps Mona's contributors see which projects are active, who owns them, their status, recent activity, and priority or risk. The dashboard should render project cards from JSON data and be runnable from VS Code's **Run Project Pulse Dashboard** configuration.

## Agent responsibilities

- **Orchestrator** coordinates the phases, assigns the listed file scopes, keeps overlapping work sequential, and verifies the integrated result.
- **Planner** researches the brief and repository, identifies dependencies and risks, and maintains this implementation plan.
- **Designer** defines the information hierarchy, accessible markup guidance, responsive card layout, typography, status and priority treatments, and visual direction. The Designer owns visual decisions and `app/styles.css`; coordinate any necessary markup guidance with the Coder before implementation.
- **Coder** implements the static dashboard and run configuration in the assigned files, follows the brief and design direction, and validates the data-to-UI flow and launch behavior.

## Phases and file assignments

### Phase 1: Plan and interface agreement

- **Owner:** Planner, coordinated by Orchestrator.
- **Files:** `docs/project-pulse-plan.md`.
- Confirm the required project fields, card content, dashboard layout constraints, launch behavior, and validation criteria before implementation.

### Phase 2: Parallel design and data definition

- **Designer — `app/styles.css`:** Specify and implement a polished, responsive card-based visual system. Include `.dashboard` and `.project-card` selectors, clear status and priority affordances, readable spacing, sufficient contrast, and visible focus states.
- **Coder — `app/project-data.json`:** Create a valid top-level `projects` array. Each project has `name`, `owner`, `status`, `recentActivity`, and `priority`, with several contributor-friendly sample projects.
- **Dependency:** Designer and Coder can work in parallel in this phase because their file assignments do not overlap. The Designer should communicate the intended dashboard structure and class hooks to the Coder before the HTML phase.

### Phase 3: Dashboard markup and data rendering

- **Owner:** Coder, using Designer's layout and accessibility guidance.
- **File:** `app/index.html`.
- Create the page with the exact title **Project Pulse**, reference `styles.css`, and load `project-data.json`. Render a visible `.project-card` for every project and show its name, owner, status, recent activity, and priority. Use semantic, accessible markup and a clear empty/error state if data cannot be loaded or contains no projects.
- **Dependencies:** Start after the Designer provides the layout and class hooks and the JSON field contract is established. This avoids mismatches between card markup, styling, and data.

### Phase 4: Run configuration and integration

- **Owner:** Coder, coordinated by Orchestrator.
- **File:** `.vscode/launch.json`.
- Add strict JSON for a launch configuration named **Run Project Pulse Dashboard**. Serve from `${workspaceFolder}/app` with `python3 -m http.server 5500`, and configure `serverReadyAction` to open `http://localhost:%s/index.html` rather than the directory root.
- **Dependencies:** The required server command and app path are known from the brief, so this configuration can be authored in parallel with Phases 2–3. Integration validation must wait until all app files and the launch configuration are present.

## Dependencies and parallel work decisions

1. The Planner's requirements and file ownership are the shared starting point.
2. Designer's styling work and Coder's JSON data work are independent and can run in parallel.
3. The Coder's `index.html` work depends on the agreed JSON contract and Designer's markup/class guidance; keep it sequential after those are communicated.
4. The launch configuration can be prepared independently because its command, port, working directory, and URL are specified. Its end-to-end check depends on the app being complete.
5. Orchestrator performs final integration review only after all four implementation files are ready. Keep edits within the assignments above to avoid file conflicts.

## Validation expectations

- Parse `app/project-data.json` as JSON; verify it contains a top-level `projects` array and every item has `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Inspect `app/index.html` for the exact **Project Pulse** title, stylesheet and JSON references, semantic/accessibility support, and a `.project-card` rendering path that displays each required project field.
- Confirm `app/styles.css` defines `.dashboard` and `.project-card`, includes responsive layout, `border-radius`, and `box-shadow`, and provides readable contrast and focus visibility.
- Parse `.vscode/launch.json` as strict JSON. Confirm the named configuration serves from `${workspaceFolder}/app` using `python3 -m http.server 5500` and opens `http://localhost:%s/index.html`.
- Run **Run Project Pulse Dashboard** in VS Code. Verify the browser opens `index.html`, not a directory listing, and that multiple project cards display the data. Check a narrow viewport and keyboard focus behavior.
- Review the browser console and server output for fetch, JSON parsing, or launch errors. Stop the preview server after validation.

## Risks and open questions

- A static page must be served over HTTP for `fetch()` to load the JSON reliably; opening `index.html` directly from disk is not a valid data-loading test.
- `serverReadyAction` must match the readiness output from the configured Python server so it opens the expected URL. Verify the actual launch in the Codespace.
- The brief does not prescribe project names, exact status/priority vocabularies, or branding beyond the Project Pulse identity. Use clear, realistic sample data and visually distinct labels without assuming an undocumented product palette.
- The brief requires the five named project fields but does not state how to handle missing or malformed data. The Coder should show a useful error/empty state rather than leaving a blank dashboard.
