# Admin Dashboard Design

[简体中文](README.md) · **English**

A dark operations dashboard built around checking resource usage and reviewing individual records. The HTML, CSS and JavaScript example connects **overview → filtered list → detail → status edit** so you can review the workflow before integrating it into an existing admin application.

[Example source](admin-dashboard-design/assets/index.html) · [Visual system](admin-dashboard-design/references/visual-system.md) · [Component and data contracts](admin-dashboard-design/references/component-patterns.md) · [Review checklist](admin-dashboard-design/references/verification.md)

## Preview locally

```sh
git clone https://github.com/matin-lauds/admin-dashboard-design.git
cd admin-dashboard-design
```

Open `admin-dashboard-design/assets/index.html` in a modern browser. The demo uses local files and synthetic data. It needs no npm packages, external fonts, API or credentials. For an HTTP preview, run this from the repository root and open [the local demo](http://127.0.0.1:8000/).

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory admin-dashboard-design/assets
```

On Windows, substitute `py -3` for `python3`. Reloading resets all edits.

## Follow one record through the interface

1. In **Overview**, compare storage, request quota and bandwidth. At 114 GB out of 100 GB, the graphic stops at its maximum while the label reads 114%. An unavailable metric shows a dash with an explanation.
2. In **Records**, choose **Pending** and search for `REC-002`. Only *Sample document* should remain. Search matches names and IDs without regard to case.
3. Open the record by name. Returning to the list preserves both filters. The separate **Edit** button opens the dialog directly.
4. Save the record as **Active**. It leaves the Pending view. Select **All** to see its new status. **Cancel** and Esc leave the original value intact.

The overview is a separate snapshot of 128 records. Editing the three sample rows leaves the overview unchanged. **Refresh** demonstrates a notification only.

## Layout and components

| Area | Design and behavior |
| --- | --- |
| Shell | A 236 px sticky sidebar, three primary KPI cards and a two-column resource area. Four graphite tones distinguish background, canvas, cards and overlays. |
| Usage | An 8 px bar and 88 px ring accompany values, units and limits. Labels make the status understandable without color. |
| Records | A segmented filter and a labeled search field narrow the list. Details and editing have separate controls. |
| Detail and feedback | A semantic table, native `dialog` and save notification. After a list redraw, focus returns to the available edit button or search field. |

[dashboard.css](admin-dashboard-design/assets/dashboard.css) applies these breakpoints cumulatively.

| Viewport | Adjustment |
| --- | --- |
| ≤ 960 px | Resource cards stack. |
| ≤ 900 px | Navigation becomes horizontal, primary KPIs stack and secondary statistics use two columns. |
| ≤ 640 px | Search spans a row and record actions can wrap below the name. |
| ≤ 480 px | Resource cards, rings and dialogs use tighter padding. |

## Connect an existing admin application

- Scope global selectors and `:root` variables to the admin entry point so public pages keep their theme.
- Replace [dashboard.js](admin-dashboard-design/assets/dashboard.js) fixtures with authorized queries. Show the interval, units and last update. Distinguish loading, empty data, no matches, failures and stale snapshots.
- Use real detail routes with browser history. Preserve filters and ignore stale search responses. Validate permissions and status transitions on the server. After a successful save, update affected metrics and record the audit event.
- Test keyboard editing, empty results, long names, 200% zoom and reduced motion. Simulate a failed save and check that the user can retry without retyping.

The demo switches local panels. Authentication, authorization, persistence and analytics APIs belong to the host. Run `node --check admin-dashboard-design/assets/dashboard.js` for a syntax check and use a browser for interaction tests.

## Use with a coding agent

Copy the inner [`admin-dashboard-design/`](admin-dashboard-design/) directory, including [`SKILL.md`](admin-dashboard-design/SKILL.md), `assets/` and `references/`, into the target project’s `.agents/skills/`. For user-wide installation, use `~/.agents/skills/`. Try this request in Codex.

> $admin-dashboard-design Keep our routes and permissions. Add over-limit, missing-data and failed-save states to the usage and detail views. Check keyboard navigation at narrow widths.

## License

[MIT](LICENSE).
