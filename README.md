# flagridge-architect

Independent Flagridge Architect Skills plugin. Distribution: **`flagridge-architect.zip`**.

## Clone / develop

```bash
git clone https://github.com/dfg-inc/flagridge-architect.git
cd flagridge-architect
npm ci
# Optional: sibling checkouts for cross-role governance
export FLAGRIDGE_BA_ROOT=/path/to/flagridge-ba
export FLAGRIDGE_DEVELOPER_ROOT=/path/to/flagridge-developer
export FLAGRIDGE_ARCHITECT_ROOT=$PWD
npm run verify
```

Governance uses pack-safe staged mirrors (never raw `file:vendor` plugin trees). CI checks out public sibling `dfg-inc` repositories — no private job tokens.

## Install

[Releases](https://github.com/dfg-inc/flagridge-architect/releases): `flagridge-architect.zip` + `release-meta.json`.

## Release

This plugin's version is independent of Core, Runtime, and the other role plugins. `ecosystem.json` records it (`policy: independent`). Core pins change only when this plugin needs a newer Core: `node tools/scripts/set-ecosystem-version.mjs --vendor <core-version>`.

Tag `v$version` on GitLab first. After that tag pipeline passes, GitHub Actions publishes the ZIP.
