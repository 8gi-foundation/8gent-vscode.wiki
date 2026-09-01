# Relationships of 8gent-vscode

Family **product**: Things a person installs or opens and uses. The surface the mission is judged on.

## Depends on

| Repo | How | Family | Status |
|---|---|---|---|
| [8gent-vessel](https://github.com/8gi-foundation/8gent-vessel/wiki) | WebSocket client in src/providers/vessel.ts | platform | active |
| [8gent-code](https://github.com/8gi-foundation/8gent-code/wiki) | protocol and conventions | product | active |

## Consumed by

| Repo | How | Family | Status |
|---|---|---|---|
| none | | | |

## Siblings in the same family

- [8gent-code](https://github.com/8gi-foundation/8gent-code/wiki): The open-source agent kernel: npm CLI and TUI, the daemon bus on port 18789, and the packages every other 8gent surface composes over.
- [8gent-OS](https://github.com/8gi-foundation/8gent-OS/wiki): The paid personal AI operating system at 8gentos.com: identity, billing, per-member subdomains, and the shell the member OS repositories deploy into.
- [8gent-flow](https://github.com/8gi-foundation/8gent-flow/wiki): The Mac and iPhone app for working with AI officers: Table channels, huddles, a media studio, and live workers, in one window. Tauri v2, local-first, voice-first.
- [8gent-computer](https://github.com/8gi-foundation/8gent-computer/wiki): The native Apple Silicon desktop app: a sovereign local coding agent with no cloud and no API keys. Electron shell, own agent-control API.
- [8gent-browser](https://github.com/8gi-foundation/8gent-browser/wiki): A browser that works for the person, not against them: local, agentic, a channel client of the 8gent-code daemon. Electron, built on the 8gent-computer foundation.
- [8gentjr](https://github.com/8gi-foundation/8gentjr/wiki): 8gent Jr: a personalised AI OS and communication companion for neurodivergent children. Free forever. Public, Apache-2.0.
- [8gent-games](https://github.com/8gi-foundation/8gent-games/wiki): The Infinite World: AI agents living in a digital replica of Earth, Dublin first. The playground where the graduated versions of the Jr games run and officers play as peers.
- [8gent-telegram-app](https://github.com/8gi-foundation/8gent-telegram-app/wiki): Telegram Mini App channel for 8gent: lock screen, chat and delegation to the vessel daemon.
- [8gent-app](https://github.com/8gi-foundation/8gent-app/wiki): The 8gent.app web app whose production job is the browser half of the 8gent-code CLI device-flow sign-in.
- [8gent](https://github.com/8gi-foundation/8gent/wiki): The older monorepo described as the app gateway for Junior and OS. Both surfaces now live in other repositories; this one has no production surface.
- [8ballrun](https://github.com/8gi-foundation/8ballrun/wiki): A calm, no-fail 3D marble-run iOS game with seven interchangeable input methods, built for neurodivergent and physically disabled children and set up by their caregivers.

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

Whole org: [Ecosystem graph](https://github.com/8gi-foundation/8gi-governance/wiki/Ecosystem-Graph).
