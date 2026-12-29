# Project Pulse Dashboard Implementation Plan

## Goal and constraints

Build Mona's lightweight, contributor-friendly Project Pulse dashboard as a static app. The UI must open from `app/index.html`, use data from a top-level `projects` array in `app/project-data.json`, and be launchable through a VS Code configuration named **Run Project Pulse Dashboard**. The Orchestrator coordinates Planner, Designer, and Coder throughout the work; no agent stages, commits, or pushes changes.

The repository currently contains the Project Pulse brief, custom agent definitions, workflow exercises, and no existing `app/` implementation or `.vscode/launch.json`. There is no application framework or package manifest to preserve, so the plan favors plain HTML, CSS, and JSON with a deterministic local preview.

## Agent responsibilities and file assignments

| Owner | Assigned files | Responsibilities |
| --- | --- | --- |
| **Planner** | Planning output only; no application files | Research the brief and repository, define phases, dependencies, risks, content shape, and validation criteria. Confirm ownership boundaries for the Orchestrator. |
| **Designer** | `app/index.html`, `app/styles.css` | Define information hierarchy and implement the polished dashboard presentation: project cards, readable spacing, status badges, priority/risk treatment, responsive layout, contrast, keyboard/focus behavior, semantic markup, and deterministic hooks such as `.dashboard` and `.project-card`. Keep the first view recognizably Project Pulse. |
| **Coder** | `app/index.html`, `app/project-data.json`, `.vscode/launch.json` | Implement the static document structure, load/render the project data without a framework, provide representative records with `name`, `owner`, `status`, `recentActivity`, and `priority`, and create a strict JSON launch configuration. Set `cwd` to `${workspaceFolder}/app` and open `index.html` rather than a directory listing. Validate behavior and report errors clearly. |
| **Orchestrator** | Coordination and integration; no implementation ownership assumed | Coordinate Planner, Designer, and Coder; preserve file scopes, resolve overlaps, sequence dependent work, review the integrated result, and report outcomes. |

Because `app/index.html` is shared by Designer and Coder, the Orchestrator must assign its structural/data-loading work first, then have Designer refine the agreed structure, or explicitly merge one agent's changes before the other starts. `app/styles.css` belongs to Designer and `app/project-data.json` belongs to Coder. `.vscode/launch.json` belongs to Coder.

## Dependencies

- Runtime dependency: a browser and a local static HTTP server/VS Code launch support. No third-party JavaScript or CSS packages are required.
- Data dependency: the renderer must know the JSON schema and stable status/priority values before the sample data is finalized.
- Layout dependency: Designer's semantic regions and class hooks must be agreed before styling and final integration.
- Launch dependency: `.vscode/launch.json` must serve from `app/` and target `index.html`; its exact `type`/command should match the available VS Code local-server tooling rather than assuming an uninstalled extension.
- Repository dependency: preserve the existing brief and agent definitions; do not modify unrelated workflow, devcontainer, or documentation files.

## Parallel work decisions

### Safe to do in parallel

1. Planner can inspect the repository, brief, and agent definitions while the Orchestrator establishes ownership.
2. Designer can prepare visual and accessibility guidance, class naming, and responsive rules while Coder defines the JSON schema and launch requirements, provided both agree on the HTML contract.
3. Coder can create and validate `app/project-data.json` and draft `.vscode/launch.json` independently of CSS work.

### Must be sequential

1. Planner's findings precede Orchestrator's final phase breakdown and assignments.
2. Coder's HTML structure/data-loading contract must precede Designer's final styling against that structure.
3. Data schema and sample values must be settled before final renderer integration and status/priority styling.
4. All implementation work must be integrated before launch testing, responsive/accessibility review, and final validation.

## Ordered implementation steps

1. **Plan and contract (Orchestrator + Planner).** Read the brief and repository conventions. Confirm the static-app approach, schema, semantic regions, agent ownership, launch target, and acceptance criteria.
2. **Define content and structure (Coder).** Create `app/project-data.json` with a top-level `projects` array and contributor-oriented sample projects. Create the initial `app/index.html` structure with a heading, summary/context area, project list container, and a deterministic path for loading/rendering JSON. Keep the markup semantic and resilient to empty/error states.
3. **Implement visual design (Designer).** Create `app/styles.css` and refine the assigned HTML structure. Add responsive cards, status badges, priority/risk emphasis, spacing, typography, contrast, focus states, and mobile behavior. Avoid relying on color alone to communicate status or priority.
4. **Add runnable support (Coder).** Create strict `.vscode/launch.json` with the **Run Project Pulse Dashboard** configuration, `cwd` set to `${workspaceFolder}/app`, and a URL/path that opens `index.html` directly.
5. **Integrate and review (Orchestrator).** Confirm selectors, JSON keys, loading behavior, and launch assumptions match. Resolve any overlap in `app/index.html` without changing the agreed ownership of CSS, data, or launch configuration.
6. **Validate and report (Orchestrator with Coder/Designer).** Run the checks below, manually inspect the rendered dashboard, record failures and fixes, and report changed files plus any remaining environment-specific launch caveat.

## Edge cases and risks

- JSON fetch may fail when `index.html` is opened via `file://`; validate through an HTTP server/VS Code launch configuration and show a useful in-page error state.
- Empty, malformed, or missing `projects` data should not leave a blank page; render an explanatory empty/error message.
- Missing optional text (for example `recentActivity`) must not break card layout or produce undefined labels.
- Unknown status or priority values should receive a readable fallback treatment rather than relying on an absent CSS class.
- Long project names, owner names, activity text, and narrow viewport widths must wrap without overflow.
- Status and priority must remain understandable for color-blind users through text labels, not color alone; maintain keyboard-visible focus.
- Avoid hard-coded paths that work only from the repository root; the launch configuration must work with `cwd` set to `app/`.
- Avoid directory listings, stale selectors, invalid JSON, JavaScript console errors, and launch configurations that depend on unavailable extensions without documenting the requirement.

## Validation expectations

- Confirm only the requested files are changed: `docs/project-pulse-plan.md` for this planning task; later implementation work should be limited to the four assigned application/configuration files.
- Parse `app/project-data.json` as strict JSON and verify `projects` is an array whose records contain `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Validate `.vscode/launch.json` as strict JSON; verify the launch name, `cwd`, and direct `index.html` target.
- Serve `app/` over HTTP and verify the dashboard, not a directory listing, opens at the launch URL.
- Check the browser console and network request for errors, including the JSON load path.
- Manually test representative active/status/priority cards, empty/error handling, long text, keyboard focus, readable contrast, and narrow/mobile widths.
- Run the repository's existing exercise validation (`bash scripts/validate-exercise.sh`) if it covers the new deliverable, and report any environment-dependent checks separately.
