# tui-utils

## Bump the plugin version on every shipped change

Any PR that changes what the plugin ships (a skill, a command, a script
under `skills/`, or the manifest itself) must bump the plugin's `version`
in both `.claude-plugin/plugin.json` and the `plugins[0]` entry of
`.claude-plugin/marketplace.json`, keeping them equal (the marketplace's
own `metadata.version` is separate and can stay). `claude plugin update`
compares the version string, not the git commit, so an unchanged version
reports "already at the latest version" and installed copies keep the old
skill text indefinitely.

Use semver loosely: bump the minor for a new or reworked skill/command, the
patch for wording fixes. Docs-only changes to `README.md` or `AGENTS.md`
don't need a bump.
