# Belfry Dashboard

Use this Agent Skill to build a dark admin dashboard around a real workflow. The HTML, CSS and JavaScript demo follows one record from a usage overview to a filtered list, a detail view and a status change.

[Skill instructions](belfry-dashboard/SKILL.md) · [Visual reference](#visual-reference) · [Noncommercial license](#license)

## Install the skill

From the target project, use the [Skills CLI](https://github.com/vercel-labs/skills) with Node.js 22.20 or newer. Choose your agent when prompted.

```sh
npx skills add matin-lauds/Belfry-Dashboard --skill belfry-dashboard
```

For a specific agent, append `-a codex` or `-a claude-code`. To install manually, copy the whole [`belfry-dashboard/`](belfry-dashboard/) folder. Check for `.agents/skills/belfry-dashboard/SKILL.md` in Codex or `.claude/skills/belfry-dashboard/SKILL.md` in Claude Code. Other [compatible agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) may use a different directory. If upgrading from a differently named copy, disable it after verifying the new installation to avoid duplicate matches.

The sample runs independently of your application. If your assistant can read local files but has no skill installer, ask it to read [SKILL.md](belfry-dashboard/SKILL.md) and follow the linked references for your task.

## Try it

In Codex, try the following prompt. In Claude Code, start it with `/belfry-dashboard` instead.

> $belfry-dashboard Adapt our admin dashboard to show missing and over-limit usage. Preserve the current filter when an edit removes a row. Test where keyboard focus lands after saving.

Check the data source for each metric, the difference between missing and zero values, and the list and focus state after a save.

## Visual reference

![Belfry usage overview with record counts, quota bars, an over-limit bandwidth ring and a missing metric](belfry-dashboard/references/preview.png)

[Preview locally](#preview-locally) to filter the list, open a detail view and edit a sample record.

### Typography

Use `--font-ui` for the 14px body and controls. The stack is `-apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif`. The 36px KPIs use bold tabular numerals. For 12px IDs, `--font-id` uses `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`. The 24px overview title uses `--font-editorial` with `"Skill Tinos", Tinos, "Noto Serif SC", Georgia, serif`.

The [local stylesheet](belfry-dashboard/assets/fonts/tinos.css) maps the bundled Latin Tinos Regular to 400 and Bold to 600–700. Keep the `fonts/` directory intact. Other families use the fonts available on the device.

## Demo files and guides

[Example source](belfry-dashboard/assets/index.html) · [Visual system](belfry-dashboard/references/visual-system.md) · [Component and data contracts](belfry-dashboard/references/component-patterns.md) · [Review checklist](belfry-dashboard/references/verification.md)

## Preview locally

```sh
git clone https://github.com/matin-lauds/Belfry-Dashboard.git
cd Belfry-Dashboard
```

Open `belfry-dashboard/assets/index.html` in a modern browser. The demo uses local files and synthetic data. It needs no npm packages, external fonts, API or credentials. For an HTTP preview, run this from the repository root and open [the local demo](http://127.0.0.1:8000/).

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory belfry-dashboard/assets
```

On Windows, substitute `py -3` for `python3`. Reloading resets all edits.

## Follow one record through the interface

1. In **Overview**, compare storage, request quota and bandwidth. At 114 GB out of 100 GB, the graphic stops at its maximum while the label reads 114%. An unavailable metric shows a dash with an explanation.
2. In **Records**, choose **Pending** and search for `REC-002`. Only *Sample document* should remain. Search matches names and IDs without regard to case.
3. Open the record by name. Returning to the list preserves both filters. The separate **Edit** button opens the dialog directly.
4. Save the record as **Active**. It leaves the Pending view. Select **All** to see its new status. **Cancel** and Esc leave the original value intact.

The overview is a separate snapshot of 128 records. Editing the three sample rows leaves the overview unchanged. Use **View records** to open the list.

## Layout and components

| Area | Design and behavior |
| --- | --- |
| Shell | A 236 px sticky sidebar, three primary KPI cards and a two-column resource area. Four graphite tones distinguish background, canvas, cards and overlays. |
| Usage | An 8 px bar and 88 px ring accompany values, units and limits. Labels make the status understandable without color. |
| Records | A segmented filter and a labeled search field narrow the list. Details and editing have separate controls. |
| Detail and feedback | A semantic table, native `dialog` and save notification. After a list redraw, focus returns to the available edit button or search field. |

[dashboard.css](belfry-dashboard/assets/dashboard.css) applies these breakpoints cumulatively.

| Viewport | Adjustment |
| --- | --- |
| ≤ 960 px | Resource cards stack. |
| ≤ 900 px | Navigation becomes horizontal, primary KPIs stack and secondary statistics use two columns. |
| ≤ 640 px | Search spans a row and record actions can wrap below the name. |
| ≤ 480 px | Resource cards, rings and dialogs use tighter padding. |
| ≤ 340 px | The usage rings stack vertically. |

## Connect an existing admin application

- Mount the demo inside one `.admin-demo` root. Keep the scoped selectors and variables when adapting components.
- Replace [dashboard.js](belfry-dashboard/assets/dashboard.js) fixtures with authorized queries. Show the interval, units and last update. Distinguish loading, empty data, no matches, failures and stale snapshots.
- Use real detail routes with browser history. Preserve filters and ignore stale search responses. Validate permissions and status transitions on the server. After a successful save, update affected metrics and record the audit event.
- Test keyboard editing, empty results, long names, 200% zoom and reduced motion. Simulate a failed save and check that the user can retry without retyping.

The demo switches local panels. Authentication, authorization, persistence and analytics APIs belong to the host. Run `node --check belfry-dashboard/assets/dashboard.js` for a syntax check and use a browser for interaction tests.

## GitHub Packages

For projects that use npm, [configure GitHub Packages authentication](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry#authenticating-to-github-packages) with `read:packages`. Add this scope to your project’s `.npmrc` and keep credentials in your user configuration.

~~~ini
@matin-lauds:registry=https://npm.pkg.github.com
~~~

~~~sh
npm install @matin-lauds/belfry-dashboard
~~~

To install the skill manually, copy `node_modules/@matin-lauds/belfry-dashboard/belfry-dashboard/` into your agent’s skills directory. You can also [download a release ZIP](https://github.com/matin-lauds/Belfry-Dashboard/releases) without registry credentials.

## License

[Noncommercial License 1.0](LICENSE) · Copyright © 2026 Amireux ([@matin-lauds](https://github.com/matin-lauds)).

You may install, use, adapt and share this version for noncommercial purposes under the license. **Commercial use requires prior written permission.** Contact [@matin-lauds](https://github.com/matin-lauds) with the intended use, distribution and duration. Earlier versions retain their original terms.

The bundled [Tinos](https://fontsource.org/fonts/tinos) files from `@fontsource/tinos` 6.0.2 retain their separate [SIL Open Font License 1.1](belfry-dashboard/assets/fonts/OFL.txt).
