# Project Pulse implementation plan

> Produced by the Planner agent.

## Goal

Build a small, runnable Project Pulse dashboard that presents project health at a glance and remains useful on desktop and narrow screens. The page should open directly from the workspace launch configuration, load its project records from JSON, and make status, priority, progress, ownership, and next actions easy to scan.

The implementation should use plain HTML, CSS, and browser JavaScript only. Avoid a build step or external runtime dependency so the dashboard is deterministic and easy to preview in a Codespace.

## Required file ownership

The Orchestrator must keep these assignments explicit and non-overlapping:

| File | Assigned agent | Responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Create the semantic page structure, accessible labels, dashboard regions, project-card containers, and script/style references. |
| `app/styles.css` | Designer | Establish the visual system, layout, responsive behavior, status and priority treatments, cards, focus states, and accessibility-conscious contrast. |
| `app/project-data.json` | Coder | Define the deterministic project dataset consumed by the page, including valid values for project name, owner, status, priority, progress, dates, summary, and next action. |
| `.vscode/launch.json` | Coder | Add a strict-JSON `pwa-chrome` browser launch configuration with `cwd` set to `${workspaceFolder}/app` and `url` set to `http://localhost:3000/index.html`. Before using this launch configuration, the developer must start `python3 -m http.server 3000 --directory app` from the workspace root. The launch configuration intentionally does not start the server because `tasks.json` is out of scope; the browser launch uses that server origin so `project-data.json` is fetched over HTTP rather than via `file://`. |

No agent may edit another agent’s assigned file. The Orchestrator owns integration review and may request a follow-up correction from the file owner rather than editing around an ownership conflict. Existing unrelated files, including `.vscode/tasks.json`, must not be changed.

## Responsibilities

### Designer

The Designer works on `app/styles.css` and is responsible for:

1. Establishing a cohesive Project Pulse visual language with a clear page header, summary/metric area, filters or legend if included, and a readable project grid.
2. Making status and priority visually distinct without relying on color alone; pair colors with text, icons, or other visible labels.
3. Styling progress indicators with understandable labels and sufficient contrast.
4. Defining responsive breakpoints so cards and summary content remain usable on narrow screens without horizontal scrolling.
5. Providing visible keyboard focus states, sensible hover states, reduced-motion-friendly transitions, and typography/spacing that support scanning.
6. Keeping selectors aligned with the structure agreed with the Coder. If a structural change is needed, document it for the Coder instead of editing `app/index.html`.

### Coder

The Coder works on `app/index.html`, `app/project-data.json`, and `.vscode/launch.json` and is responsible for:

1. Building semantic, accessible HTML with one clear page heading, meaningful landmark regions, headings for sections, and accessible names for interactive or informative elements.
2. Loading `project-data.json` through browser JavaScript and rendering the project records into the agreed card structure. Handle loading and malformed-data failures with a visible, useful message.
3. Keeping data-driven content out of duplicated markup where practical. The JSON schema must be documented in the plan or adjacent code comments and used consistently by every rendered card.
4. Providing status, priority, progress, owner, dates, summary, and next-action content in text as well as any visual treatment.
5. Creating a launch configuration that opens `index.html` rather than a directory listing, uses the app directory as its working directory, and does not add comments or invalid JSON.
6. Validating the page by starting the manual local static server and then
   using the configured browser launch flow; do not rely on `file://` behavior
   for JSON fetches.

### Orchestrator

The Orchestrator coordinates the phases, confirms file ownership, resolves the HTML/CSS contract before implementation, checks that the JSON fields are represented in the UI, and performs the final integration and validation review. The Orchestrator does not stage, commit, or push changes.

## HTML/CSS and data contracts

The written HTML/CSS hooks and data contracts in this plan are the agreed
implementation contract. Any change to them requires Orchestrator approval
before an agent edits an assigned file.

The Coder and Designer must use this concrete HTML/CSS contract. The Coder owns the
markup and must provide these hooks; the Designer owns their styling and must not
rename them:

- `#app` is the page root.
- `#dashboard-header` contains the page heading and introductory copy.
- `#summary` is the summary/metric region, with each metric using `.summary-card`.
- `#project-section` contains the project heading, status/priority legend if used,
  loading/empty/error messaging, and `#project-grid`.
- `#project-grid` is the container for rendered cards. Every project is one
  `.project-card` with `data-status` and `data-priority` attributes.
- Within each `.project-card`, use `.project-card__header`,
  `.project-card__name`, `.project-card__owner`, `.project-card__status`,
  `.project-card__priority`, `.project-card__progress` (including a native
  progress element or equivalent text), `.project-card__date`,
  `.project-card__summary`, and `.project-card__next-action`.
- `#data-message` is the live region for loading, empty, malformed-record, and
  fetch-error messages; it must remain available even when `#project-grid` has
  no cards.

The Designer may add descendant selectors and visual utility classes, but these
IDs and classes are the stable integration surface. The Coder must keep status,
priority, progress, owner, date, summary, and next-action values as readable
text, not only CSS or color.

`app/project-data.json` must contain exactly one top-level object with a
`projects` property that is an array:

```json
{
  "projects": [
    {
      "name": "Project name",
      "owner": "Team or person",
      "status": "On track",
      "priority": "High",
      "progress": 72,
      "targetDate": "2026-12-18",
      "summary": "Short health summary.",
      "nextAction": "The next concrete action."
    }
  ]
}
```

The closed status vocabulary is exactly: `On track`, `At risk`, `Blocked`, and
`Complete`. The closed priority vocabulary is exactly: `Low`, `Medium`, `High`,
and `Critical`. Use a small representative set of projects that demonstrates
each supported status and priority treatment. Keep `progress` numeric and
bounded from 0 through 100. Use ISO dates so the browser can format them
predictably.

Each record must contain non-empty strings for `name`, `owner`, `status`,
`priority`, `targetDate`, `summary`, and `nextAction`, plus numeric `progress`.
`targetDate` is exactly a real calendar date in ISO `YYYY-MM-DD` format
(four-digit year, two-digit month, and two-digit day); it must not include a
time or timezone. Malformed records are records missing a required field,
using a value of the wrong type, using a status or priority outside the closed
vocabularies, or having progress outside 0–100 (or a target date that is not a
real calendar date in the required ISO format). The renderer must
skip malformed records, count/report them in the visible `#data-message`
message, and still render all valid records. If every record is malformed, it
must show an informative no-valid-projects message and no cards; a malformed
top-level payload or failed fetch must show an error message instead of
silently rendering an empty dashboard. An empty, valid `projects` array must
show a distinct empty-state message.

## Execution order and dependencies

### Phase 1: contract and inspection — sequential

1. The Orchestrator confirms the requested dashboard scope, inspects the repository, and records the four file assignments above.
2. The Coder and Designer agree on the HTML class/id contract, the JSON field names, and the states that must be represented before implementation starts.
3. The Orchestrator confirms that no work requires edits outside the assigned files. This phase is sequential because both implementation streams depend on the shared structure and data contract.

### Phase 2: implementation — parallel after Phase 1

Once the contract is agreed, the following can proceed in parallel because ownership is non-overlapping:

- The Designer implements `app/styles.css`, including responsive and accessibility states.
- The Coder implements `app/index.html`, creates `app/project-data.json`, and adds `.vscode/launch.json`.

The Coder should use stable semantic hooks and the agreed class names while the Designer styles those hooks. Neither agent should rewrite the other’s file. If the Coder needs a visual hook not in the contract, pause and notify the Orchestrator; do not make an uncoordinated CSS or markup change.

### Phase 3: integration — sequential

After both streams finish, the Orchestrator checks the rendered result as one unit:

1. Confirm the HTML references the stylesheet and the data-loading script correctly.
2. Confirm the HTTP launch flow serves `app/` at `http://localhost:3000/`, opens
   `http://localhost:3000/index.html`, and lets the page fetch
   `http://localhost:3000/project-data.json` successfully.
3. Confirm every JSON field is displayed or intentionally used by the renderer.
4. Confirm CSS selectors match the actual markup and that missing/empty/error states remain styled.
5. From the workspace root, start `python3 -m http.server 3000 --directory app`
   before using the `pwa-chrome` configuration in `.vscode/launch.json`. The
   launch configuration intentionally does not start the server because
   `tasks.json` is out of scope. If the server is absent, the expected result
   is a browser connection error (for example, `ERR_CONNECTION_REFUSED`) and
   the dashboard cannot load; this is an environment/setup failure, not a
   successful application validation.
6. Request targeted fixes from the owning agent for any issue, then repeat integration checks.

Integration must be sequential because it depends on both parallel deliverables being present.

## Validation expectations

Each agent should validate its own assigned files before handing them back:

- **Designer:** check layouts at a 1280px-wide desktop viewport and a 375px-wide
  narrow viewport, readable contrast, visible keyboard focus, non-color
  status/priority cues, no accidental horizontal overflow, and graceful
  wrapping of long names or actions.
- **Coder:** validate JSON syntax, required fields and value ranges, semantic heading/landmark structure, data loading over HTTP, empty/error handling, and launch configuration syntax. Confirm `cwd` is exactly `${workspaceFolder}/app` and the launch target is `index.html`.

The reproducible JSON syntax checks are:

```sh
python3 -m json.tool app/project-data.json
python3 -m json.tool .vscode/launch.json
```

Both commands must complete successfully before handoff.

The Orchestrator’s final checklist is:

- `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist and only their assigned agents changed them.
- The browser opens `app/index.html` rather than a directory listing.
- The dashboard renders all valid project records from JSON without hard-coded duplicate cards.
- Status, priority, progress, owner, target date, summary, and next action are visible and understandable.
- Loading, empty, malformed-record, malformed-payload, and fetch-error states produce informative UI messages.
- The layout works at 1280px and 375px widths, with no clipped content or unusable controls.
- Keyboard navigation and focus indication work; semantic structure and accessible text are present.
- No external network dependency is required to render the sample dashboard.
- A local static-server smoke test completes without console errors or failed data requests.
- The plan's file-ownership, parallel/sequential execution, and validation expectations are followed; no staging, commit, or push is performed.

## Completion criteria

The plan is complete when the four assigned implementation files are integrated, the launch configuration opens the dashboard, the sample data renders through the agreed contract, the responsive/accessibility checks pass, and any remaining risk is explicitly reported by the Orchestrator.
