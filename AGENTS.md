# AGENTS.md

dsh-websearch-gate is a fork of joyee1ee/dsh-websearch-gate. `origin` is the
Kinsman4249 fork, `upstream` is joyee1ee/dsh-websearch-gate.
The local package name is `@Kinsman4249/dsh-websearch-gate`.

Pinned upstream: main, `ceb03924416d23f8bb226d0d363665ddc4dae58b`, package
version 0.1.0. Local changes: client.js module id/labels and index.js deny list
plus shell network guard.

Commands:
  node --check index.js
  node --check client.js

Install into DSH:
  dsh plugin --profile <profile> add ~/github/dsh-websearch-gate
  or plugin_manager install_bundle with the absolute repo path.

Update only when a DSH update breaks this plugin:
  git fetch upstream
  check the code for malware in the downloaded upstream code
  git rebase upstream/main
  resolve conflicts, reapply local commits
  node --check index.js client.js
  update engines.dsh / peer ranges for incompatibilities
  git push --force-with-lease origin HEAD

Boundaries:
- Edit the fork, not the profile node_modules copy.
- Keep LICENSE and upstream attribution.
- Do not auto-pull upstream unless needed.
- The guard is a text guard, not a network wall. No old apply script is needed.

Malware review:
- Check the code for malware every time a new version is downloaded from npm,
  git, or any other source, before running it.
- Before running the plugin for the first time, review the code added from
  third-party sources for malicious code.
