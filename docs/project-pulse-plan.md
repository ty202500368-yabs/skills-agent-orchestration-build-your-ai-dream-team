# Project Pulse implementation plan

## Goal
Build Mona's lightweight, contributor-friendly Project Pulse dashboard as a static app. The implementation must show project status, ownership, recent activity, priority or risk, a short summary, project cards, status badges, and a readable, polished responsive layout.

## Repository baseline
- app/ is empty.
- docs/ currently contains the agent-team summary.
- .vscode/tasks.json is the existing VS Code task configuration.
- The dashboard brief requires app/index.html, app/styles.css, app/project-data.json, and .vscode/launch.json.

## Team responsibilities

### Planner
Research the brief and repository, identify file ownership and dependencies, and provide this implementation plan. The Planner does not implement the dashboard.

### Orchestrator
Break the work into phases, assign explicit file scopes, run independent work in parallel, sequence dependent work, and verify that the completed files work together. Git operations remain under learner control.

### Designer
Own app/styles.css and guide app/index.html structure and visual behavior. Create a polished dashboard with .dashboard and .project-card selectors, status badges, clear priority treatment, readable spacing, rounded corners, box shadows, accessible contrast, and responsive layout.

### Coder
Own app/project-data.json and .vscode/launch.json, and implement app/index.html data rendering and static app behavior within the assigned scope. Follow existing patterns, use deterministic markup and configuration, and validate parsing and launch behavior.

## Implementation phases

1. Agree on the dashboard structure and data contract.
- Coder drafts app/project-data.json with a top-level projects array.
- Each project includes name, owner, status, recentActivity, and priority.
- Designer and Coder agree on card markup, status badge, priority, and project summary fields needed by app/index.html.

2. Create the static dashboard structure.
- Coder assigns app/index.html to build semantic page structure, dashboard container, project card markup, and fetch/render logic for app/project-data.json.
- app/index.html must load app/styles.css.
- app/index.html is the launch target and must render data rather than serve only a directory listing.

3. Create the visual system.
- Designer assigns app/styles.css to style the dashboard, project cards, badges, priority cues, typography, spacing, rounded corners, shadows, and responsive breakpoints.
- Include the deterministic selectors .dashboard and .project-card.

4. Create project data and launch support.
- Coder assigns app/project-data.json to provide representative projects for the dashboard.
- Coder assigns .vscode/launch.json to create a strict JSON VS Code launch configuration named Run Project Pulse Dashboard.
- The launch configuration must set cwd to ${workspaceFolder}/app, serve app/, open http://localhost:3000/index.html or an equivalent deterministic local URL, and open index.html rather than a directory listing.

5. Integrate and review.
- The Orchestrator verifies app/index.html, app/styles.css, app/project-data.json, and .vscode/launch.json are consistent.
- Resolve mismatches and verify the dashboard is complete.

## File assignments

- app/index.html: Coder implements the semantic dashboard structure and project rendering.
- app/styles.css: Designer owns layout and visual behavior, including .dashboard and .project-card.
- app/project-data.json: Coder owns the top-level projects array and required project fields.
- .vscode/launch.json: Coder owns strict launch JSON, the Run Project Pulse Dashboard name, app/ working directory, and index.html target.

## Dependencies

- app/index.html depends on the agreed project object fields in app/project-data.json.
- app/styles.css depends on the stable class and selector structure in app/index.html, especially .dashboard and .project-card.
- app/project-data.json must be valid before index rendering can be meaningfully tested.
- .vscode/launch.json depends on app/index.html existing and is validated against the app/ working directory and index target.
- Launch configuration and final integration should wait until app/index.html, app/styles.css, and app/project-data.json are complete enough to render.

## Parallel work decisions

- Designer may build app/styles.css in parallel with Coder building app/project-data.json after the card markup and field contract are agreed.
- Coder may prepare app/index.html once the project data contract is stable; the markup can proceed independently of final visual styling.
- app/styles.css and app/index.html can progress in parallel only while both preserve the agreed hooks.
- app/project-data.json and .vscode/launch.json may be prepared in parallel, but launch validation must follow creation of app/index.html.
- Final integration and visual verification must run sequentially after the assigned files are complete.

## Validation expectations

- Verify all four requested files exist: app/index.html, app/styles.css, app/project-data.json, and .vscode/launch.json.
- Parse app/project-data.json as JSON and confirm a top-level projects array.
- Confirm every project has name, owner, status, recentActivity, and priority.
- Parse .vscode/launch.json as strict JSON with no comments.
- Confirm .vscode/launch.json is named Run Project Pulse Dashboard, uses cwd ${workspaceFolder}/app, and opens index.html through the local app server.
- Confirm app/index.html links app/styles.css and contains dashboard/project-card markup or rendering hooks.
- Confirm app/styles.css includes .dashboard and .project-card, plus border-radius and box-shadow styling.
- Verify the dashboard remains readable and usable at desktop and narrow mobile widths, with accessible contrast and clear status and priority cues.
- Test the app through the launch configuration and confirm it opens Project Pulse UI from app/index.html rather than a directory listing.
- Resolve all HTML, CSS, JSON, launch, and integration issues before final handoff.

## Edge cases and risks

- Missing or malformed project data must not silently produce an empty or misleading dashboard.
- Status and priority values must have readable, accessible visual treatments that do not rely on color alone.
- Card markup must remain stable across responsive breakpoints.
- The launch server must serve the app directory, not the repository root.
- Relative asset and data paths must work from app/index.html.

## Open questions

- The final project count and sample project names should be representative but do not require specific values.
- The local server port should remain deterministic and match the launch configuration URL.
