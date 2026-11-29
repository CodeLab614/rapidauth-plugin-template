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

## Verify from a RapidAuth host

Use the [local test procedure](README.md#test-from-a-rapidauth-host) on a
compatible RapidAuth checkout. Set the plugin version and the tested host
range in `plugin.json`. Run the installed plugin's own tests, TypeScript,
lint and any applicable integration checks. For Prisma contributions, verify
deployment on an empty database and on a database with the prior plugin
schema when an upgrade path exists.

A Better Auth factory is loaded by the generated plugin registry when the
host resolves navigation or configures authentication. Keep database
initialization and queries inside the actions, endpoints or hooks that use
them. A write split across Prisma and Better Auth must use the same database
transaction when the operation must succeed or roll back as a unit.

## Keep the shared templates current

When plugin work reveals a reusable setup or verification step, update
[the plugin template](https://github.com/CodeLab614/rapidauth-plugin-template)
with the example or instructions. Put changes to the installer, generated
files, host hooks or host authoring guide in
[the RapidAuth template](https://github.com/CodeLab614/rapidauth). Follow each
repo's review workflow and link the change so people working on other plugins
can apply it. Plugin-specific behavior belongs in that plugin's repository.

GitHub copies the template when a plugin repo is created. For a plugin
already in development, review the current template on GitHub and apply the
relevant changes to the plugin's own files.
