# RapidAuth starter plugin

Use this directory as the root of a RapidAuth plugin repository. It
contributes a dashboard page and a navigation label in English and Spanish.

## First step after using this template

In your new repository, open [`plugin.json`](plugin.json) and replace the `id`
value `starter` with your plugin's stable ID. For example, the Organizations
plugin uses `organizations`. See [the plugin ID rules](AGENTS.md#first-step-for-a-new-plugin).

## Second step after using this template

Update the new repository's README with the plugin's name and what it
contributes. Use the new ID in the dashboard route, installation commands,
and test path. See [the README checklist](AGENTS.md#second-step-for-a-new-plugin).

| File | Purpose |
| --- | --- |
| [`plugin.json`](plugin.json) | Plugin ID, version, compatible releases and contributions |
| [`src/page.tsx`](src/page.tsx) | Page rendered at `/dashboard/extensions/starter` when the plugin is installed |
| [`messages/en.json`](messages/en.json) and [`messages/es.json`](messages/es.json) | Localized navigation and page titles |
| [`src/page.test.tsx`](src/page.test.tsx) | Vitest check for both page titles in a RapidAuth host |

After updating the README, confirm the RapidAuth range you tested and update
both message catalogs. Include the license chosen for your plugin before
publishing. A stable tag such as `v1.0.0` must match the version in `plugin.json`.

To test a local tag, point the official-source catalog of a disposable
RapidAuth checkout at this Git repository. From that host, install the
exact version and run the page test. Substitute your plugin ID for `starter`
in the catalog and the example commands below.

```bash
bun run plugin:install starter@1.0.0 --dry-run
bun run plugin:install starter@1.0.0
bun run test plugins/starter/src/page.test.tsx
```

The host author's guide gives the catalog setup and the publication steps.
It lives at `docs/en/21-plugin-development.md` and
`docs/es/21-desarrollo-de-plugins.md` in RapidAuth.
