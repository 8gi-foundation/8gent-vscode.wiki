# Relationships of 8gent-vscode

Family **product**: Things a person installs or opens and uses. The surface the mission is judged on.

## Depends on

| Repo | Kind | How | Family | Status |
|---|---|---|---|---|
| `8gent-vessel` (Foundation, private) | runtime | WebSocket client in src/providers/vessel.ts | platform | active |
| `8gent-code` (Foundation, private) | contract | protocol and conventions | product | active |

## Consumed by

| Repo | Kind | How | Family | Status |
|---|---|---|---|---|
| none | | | | |

## Siblings in the same family

- `8gent-code` (Foundation, private): The open-source agent kernel: npm CLI and TUI, the daemon bus on port 18789, and the packages every other 8gent surface composes over.
- `8gent-OS` (Foundation, private): The paid personal AI operating system at 8gentos.com: identity, billing, per-member subdomains, and the shell the member OS repositories deploy into.
- `8gent-flow` (Foundation, private): The Mac and iPhone app for working with AI officers: Table channels, huddles, a media studio, and live workers, in one window. Tauri v2, local-first, voice-first.
- `8gent-computer` (Foundation, private): The native Apple Silicon desktop app: a sovereign local coding agent with no cloud and no API keys. Electron shell, own agent-control API.
- `8gent-browser` (Foundation, private): A browser that works for the person, not against them: local, agentic, a channel client of the 8gent-code daemon. Electron, built on the 8gent-computer foundation.
- [8gentjr](https://github.com/8gi-foundation/8gentjr) ([wiki](https://github.com/8gi-foundation/8gentjr/wiki)): 8gent Jr: a personalised AI OS and communication companion for neurodivergent children. Free forever. Public, Apache-2.0.
- `8gent-games` (Foundation, private): The Infinite World: AI agents living in a digital replica of Earth, Dublin first. The playground where the graduated versions of the Jr games run and officers play as peers.
- `8gent-telegram-app` (Foundation, private): Telegram Mini App channel for 8gent: lock screen, chat and delegation to the vessel daemon.
- `8gent-app` (Foundation, private): The 8gent.app web app whose production job is the browser half of the 8gent-code CLI device-flow sign-in.
- `8gent` (Foundation, private): The older monorepo described as the app gateway for Junior and OS. Both surfaces now live in other repositories; this one has no production surface.
- `8ballrun` (Foundation, private): A calm, no-fail 3D marble-run iOS game with seven interchangeable input methods, built for neurodivergent and physically disabled children and set up by their caregivers.

## Neighbourhood graph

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

Text form of the same edges:

- 8gent-vscode depends on 8gent-vessel (runtime): WebSocket client in src/providers/vessel.ts
- 8gent-vscode depends on 8gent-code (contract): protocol and conventions
- 8gent-vessel depends on 8gent-code (contract): composes over packages/harness as the canonical module contract
- 8gent-code depends on 8gent-vessel (deploy): deploys its daemon to eight-vessel.fly.dev per DEPLOYMENT.md
- 8gent-code depends on Skills (runtime): loads the markdown skill definitions the harness runs
- 8gent-code depends on 8gi-governance (docs): governance, security and onboarding markdown originate there

