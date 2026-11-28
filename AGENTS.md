# RapidAuth plugin starter instructions

## First step for a new plugin

In a repository created from this template, open [`plugin.json`](plugin.json)
and replace `starter` in `id` with the plugin's stable ID before adapting the
example or testing installation. Start the ID with a lowercase letter. Use
lowercase letters and digits, with single hyphens between groups if needed.

Use the same ID in the RapidAuth source catalog and in installation commands.
RapidAuth installs the code under `plugins/<id>/` and mounts the example
dashboard page at `/dashboard/extensions/<id>`. For example, the Organizations
plugin uses `organizations` as its ID.

## Second step for a new plugin

Update [`README.md`](README.md) with the plugin's name, what it currently
contributes, and how to try it. Use the ID from `plugin.json` in the dashboard
route, installation commands, and test path. Match the version in the local
tag and installation commands to the version declared in `plugin.json`.
