# 8gent-vscode in the 8GI ecosystem

> 8gent for VS Code: a local-first agent in the editor, connecting to the vessel daemon.

| | |
|---|---|
| Family | **product**: Things a person installs or opens and uses. The surface the mission is judged on. |
| Status | **maintenance**. Last substantive commit 2026-04-25; vessel client on Daemon Protocol v1.0 while the browser is on v1.3; 1 open issue. |
| Owner | 8TO Rishi |
| Through-lines | `tl:sovereign` Runs on the person's own machines, owns its memory, depends on no vendor; `tl:cross-platform` One daemon, many bodies; `tl:adopted` Escapes n=1 |
| Visibility | unknown (intent: public) |
| Licence | unknown (intent: Apache-2.0) |
| Default branch | unknown |
| Last push | unknown |
| Open issues / PRs | unknown |
| Canonical checkout | `~/8gent-vscode` |

## Why this is its own repository

A VS Code extension has its own marketplace packaging and the extension host as its runtime.

## Depends on

- [8gent-vessel](https://github.com/8gi-foundation/8gent-vessel): WebSocket client in src/providers/vessel.ts ([wiki](https://github.com/8gi-foundation/8gent-vessel/wiki))
- [8gent-code](https://github.com/8gi-foundation/8gent-code): protocol and conventions ([wiki](https://github.com/8gi-foundation/8gent-code/wiki))

## Consumed by

- nothing inside the org depends on this repo

## Roadmap

Epics are GitHub issues labelled `epic` plus one of `P0` `P1` `P2` `P3`. Live view: [Roadmap wiki page](https://github.com/8gi-foundation/8gent-vscode/wiki/Roadmap), [open epics](https://github.com/8gi-foundation/8gent-vscode/issues?q=is%3Aissue+is%3Aopen+label%3Aepic).

## Neighbourhood

```mermaid
graph LR
  r_8gent_vscode["8gent-vscode"]
  r_8gent_vessel["8gent-vessel"]
  r_8gent_code["8gent-code"]
  r_8gent_vscode --> r_8gent_vessel
  r_8gent_vscode --> r_8gent_code
  r_8gent_vessel --> r_8gent_code
  r_8gent_code --> r_8gent_vessel
  style r_8gent_vscode stroke-width:3px
```

Full map: [8GI Org Atlas](https://github.com/8gi-foundation/8gi-governance/blob/main/docs/8GI-ORG-ATLAS.md) and the [ecosystem hub wiki](https://github.com/8gi-foundation/8gi-governance/wiki). Rendered 2026-09-01.
