# Web Search Gate

Web Search Gate is a per-session switch for [DeepSeek Harness](https://deepseek.com) that hides the built-in `web_search` tool from the model. Turn it off in a session and the tool disappears from that session's tool schema, so the model can't see or call it. Turn it back on and the tool returns without a restart.

Package name: `@Kinsman4249/dsh-websearch-gate` (upstream package `dsh-websearch-gate`). Upstream source: [joyee1ee/dsh-websearch-gate](https://github.com/joyee1ee/dsh-websearch-gate).

## Changes in this fork

- Package renamed to `@Kinsman4249/dsh-websearch-gate`; bundle row, client module id, metadata, and README install/manual/uninstall commands updated.
- README rewritten English-only in direct practical voice.
- Added icon.svg and wired icon metadata and exports.
- Local fork changes: client module id and labels cover search and fetch; index denies `web_search`, `web_fetch`, and `web_research` and inspects shell network commands. The guard is a text guard, not a network wall.
- Release history and tags are in [CHANGELOG.md](CHANGELOG.md).

## Pinning for cybersecurity

This repo keeps the upstream fork [joyee1ee/dsh-websearch-gate](https://github.com/joyee1ee/dsh-websearch-gate) pinned at commit `ceb0392` (upstream package version `0.1.0`) for cybersecurity reasons. The automated tooling chain checks downloaded upstream code to prevent upstream attacks, and the local repo keeps the reviewed upstream version fixed. Local fork changes on top of the pinned upstream are listed under Changes in this fork.

## DSH compatibility

Tested DeepSeek Harness versions and the release/branch to use for each:

| DSH version | Release/branch to use | Verification notes |
|---|---|---|
| `0.4.0-rc.2` | `main`, release `v0.3.1` (package `0.3.1`) | macOS desktop 2026-12-29: syntax checks pass; live `/websearch-toggle/state?session=verify-rc2` HTTP 200 `{enabled:true}`; row active |
| `0.4.0-rc.1` | `main`, release `v0.2.5` (package `0.1.0`) | macOS desktop: live `/websearch-toggle/state` returns 200; web tools work |
| `0.3.0-rc.4` / `rc.5` | `main`, release `v0.2.5` (package `0.1.0`) | Linux web rc.4: `web_search`, `web_fetch`, and `web_research` disabled and bash `curl` blocked; rc.5: live toggle off rejected `web_search` and restored on |

## Install

### Direct from GitHub (no clone needed)

- DSH UI: Plugins -> Add plugin -> Git repository, paste `https://github.com/Kinsman4249/dsh-websearch-gate.git`.
- CLI: `dsh plugin --profile <profile> add git+https://github.com/Kinsman4249/dsh-websearch-gate.git`.

### From a local clone

```bash
git clone https://github.com/Kinsman4249/dsh-websearch-gate.git <path-to-repo>
dsh plugin --profile <profile> add <path-to-repo>
```

Manual install: `pnpm add <path-to-repo> --dir <profile-dir>`, then add the bundle to `<profile-dir>/package.json` (the default profile directory is `~/.dsh/profiles/<profile>`):

```json
{
  "dsh": {
    "profile": {
      "bundles": ["...", "@Kinsman4249/dsh-websearch-gate"]
    }
  }
}
```

Restart DeepSeek Harness once. The switch appears in the composer, right of the permission control.

## Use

- The trigger shows a globe and the label `Web search`.
- On (default): the session keeps the shipped tool set.
- Off: every agent of that session gets `ctx.tools.restrict({ deny: ['web_search'] })`, so the model no longer receives the tool's schema; a call guard blocks it even if the schema is still in flight.
- State is stored per session in `$DSH_HOME/websearch-toggle.json` (`~/.dsh/websearch-toggle.json`). Delete the file to reset every session to on.

## Configuration

The bundle row accepts an optional `denyTools` list (default `["web_search"]`):

```yaml
- id: websearch-toggle
  config:
    denyTools:
      - web_search
      - web_fetch
```

## Compatibility

Personally tested on DSH 0.4.0-rc.1/rc.2 desktop and Linux web 0.3.0-rc.4/rc.5 (live `/websearch-toggle/state` returns HTTP 200 on rc.2). It relies on internals that may change between releases: the `conversation.input.left` composer slot, the `web_search` tool name, `ctx.tools.restrict` / `ctx.tools.guard`, and `ctx.webServer.register`. Check the slot and tool names when upgrading the host.

## Uninstall

1. Remove `@Kinsman4249/dsh-websearch-gate` from `dsh.profile.bundles` in the profile `package.json`.
2. `pnpm remove @Kinsman4249/dsh-websearch-gate --dir <profile-dir>` (default `~/.dsh/profiles/<profile>`).
3. Delete `$DSH_HOME/websearch-toggle.json` (default `~/.dsh/websearch-toggle.json`).
4. Restart DeepSeek Harness.

## License

MIT

## Local fork and patch

This repo is the Kinsman4249 fork of `joyee1ee/dsh-websearch-gate`. `origin` is the fork and `upstream` is the base repo. The fork is pinned at upstream commit `ceb0392`, upstream package version 0.1.0.

Local changes on DSH 0.3.0-rc.4:

- `client.js` registers the browser module under `@Kinsman4249/dsh-websearch-gate` instead of `dsh-websearch-toggle`; labels and hints cover search and fetch.
- `index.js` denies `web_search`, `web_fetch`, and `web_research`; `bash` and `pwsh` command lines are inspected for network commands such as `curl`.
- The guard is a text guard, not a network wall. Scripts, interpreters, compiled binaries, and already-running processes can bypass it.

No old apply script is needed; the client/index changes live in this fork.

Verified on the Linux rc.4 web profile after switching the Session off:

- `web_search` -> `Error: web_search is disabled for this session`
- `web_fetch` -> `Error: web_fetch is disabled for this session`
- `web_research` -> `Error: web_research is disabled for this session`
- `bash` `curl` -> `Error: bash network command is disabled for this session`
- `bash` `echo hello` still runs.
