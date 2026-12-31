---
name: belfry-dashboard
description: Design or extend a compact graphite-dark administrative dashboard, including sidebar navigation, KPI cards, usage rings and bars, searchable record lists, details, tables, forms, dialogs, and responsive accessible states. Use for admin consoles and operator workspaces, not consumer pages.
license: Noncommercial use only. See LICENSE for terms and commercial permissions.
---

# Belfry Dashboard

1. Inspect the host application's admin navigation, tokens, spacing, typography, components, motion and data contracts. Preserve existing unrelated interfaces. Keep administrator styling isolated from consumer pages.
2. Organize around an overview, operational sections, record list, and focused detail. Keep the active navigation visible. Group related sections without burying frequent tasks.
3. Read the [visual system](references/visual-system.md) and adapt the [component patterns](references/component-patterns.md). Open [the local demo](assets/index.html) relative to this file. The [stylesheet](assets/dashboard.css) and [interaction script](assets/dashboard.js) target one `.admin-demo` workspace. Port the needed components to the host's admin root and router. Keep the sample records out of real data paths.
4. Use modest graphite elevation, line icons and quiet separators. Align repeated statuses and actions. Keep units, timestamps and unavailable metrics explicit. Never invent missing values. Pair chart colors with readable values and status labels.
5. Wire real navigation, state, filters, loading/error/empty, and accessible modal actions. Keep server-side authorization, validation, secrets and auditing independent of the UI. A hidden button is not authorization.
6. Run the [verification checklist](references/verification.md) and test desktop, mobile, keyboard, long text, unavailable metrics, failed requests and reduced motion before delivery. Report what actually ran.

## Typography

Use the [font tokens](references/visual-system.md#typography) on the admin root. The UI stack starts with `-apple-system`, `BlinkMacSystemFont` and Segoe UI, with PingFang SC and Microsoft YaHei for Chinese text. Keep controls and tables in sans serif, use tabular numerals for measurements and `ui-monospace` with local fallbacks for IDs. For a new Belfry screen, use the [local Tinos](assets/fonts/tinos.css) and Noto Serif SC heading stack on page titles. Keep established host type if present. Check that translated labels and numbers still align with the fonts available on the device.

The example uses synthetic data. Retain the host's authentication and data services. Avoid new dependencies unless the task requires them.

For UI work, compare the rendered result with the [visual reference](references/preview.png). Keep the [font files and notices](assets/fonts/) together if reusing the sample styles.
