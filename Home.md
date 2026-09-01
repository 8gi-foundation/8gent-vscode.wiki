# 8gent-vscode in the 8GI ecosystem

> 8gent for VS Code: a local-first agent in the editor, connecting to the vessel daemon.

| | |
|---|---|
| Family | **product**: Things a person installs or opens and uses. The surface the mission is judged on. |
| Status | **frozen** |
| Through-lines | `tl:sovereign` Runs on the person's own machines, owns its memory, depends on no vendor; `tl:cross-platform` One daemon, many bodies; `tl:adopted` Escapes n=1 |

## Why this is its own repository

A VS Code extension has its own marketplace packaging and the extension host as its runtime.

## Depends on

- `8gent-vessel` (Foundation, private), runtime: WebSocket client in src/providers/vessel.ts
- `8gent-code` (Foundation, private), contract: protocol and conventions

## Consumed by

- nothing inside the org depends on this repository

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

Solid arrows are runtime, build, deploy, contract, install or template couplings. Dashed arrows are documentation or planned links.

This page is generated from the 8GI Foundation's ecosystem manifest (updated 2026-09-01). Wiki: [8gent-vscode](https://github.com/8gi-foundation/8gent-vscode/wiki).

| Live on GitHub | |
|---|---|
| Visibility | public |
| Licence on GitHub | Apache-2.0 |
| Default branch | main |
| Last push | 2026-08-20 |
| Open issues / PRs | 1 / 0 |
| Open epics | 0 |

_Rendered 2026-09-01._
