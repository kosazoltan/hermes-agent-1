# hermes-agent-upstream — projekt-tudás

> Felhalmozott tudás. Kézzel bővítendő: új tudás / döntés / buktató ide kerül. A `GEN:` blokkokat a
> `scripts/projekt-tudas-sync.py` (Hermes-agent repó) frissíti; a többit soha nem írja felül.

## Cél
- An AI agent with advanced tool-calling capabilities, featuring a flexible toolsets system for organizing and managing tools. (forrás: package.json)

## Stack
- Node.js / npm (`package.json`)
- Python (pyproject) (`pyproject.toml`)
- Docker (`Dockerfile`)
- Docker Compose (`docker-compose.yml`)
- Fő npm-függőségek: `@streamdown/math`, `agent-browser`

## Kulcsparancsok
- `npm run postinstall` → `echo '✅ Browser tools ready. Run: python run_agent.py --help'`
- `npm run install:root` → `npm install --workspaces=false`
- `npm run install:web` → `npm install --workspace web`
- `npm run install:tui` → `npm install --workspace ui-tui`
- `npm run install:desktop` → `npm install --workspace apps/desktop`
- `npm run audit:root` → `npm audit --workspaces=false`
- `npm run audit:web` → `npm audit --workspace web`
- `npm run audit:tui` → `npm audit --workspace ui-tui`
- `npm run audit:fix:root` → `npm audit fix --workspaces=false`
- `npm run audit:fix:web` → `npm audit fix --workspace web`
- `npm run audit:fix:tui` → `npm audit fix --workspace ui-tui`
- `npm run check` → `npm run --ws check`
- `npm run fix` → `npm run --ws fix`

## Konvenciók
- A kötelező szabályok forrása: `AGENTS.md` (a `.hermes.md` tükrözi). Fő fejezetei: Hermes Agent - Development Guide; Machine-local companion repository (required context); What Hermes Is; Contribution Rubric — What We Want / What We Don't; Development Environment; Prefer .venv; fall back to venv if that's what your checkout has.; Project Structure; TypeScript Style; File Dependency Chain; AIAgent Class (run_agent.py); CLI Architecture (cli.py); TUI Architecture (ui-tui + tui_gateway)

## Döntések
- ismeretlen (ide: dátum — döntés — indok)

## Buktatók
- ismeretlen (ide: tünet — ok — megoldás)

## Kapcsolódó
- Hermes-projekt: `hermes-agent-upstream` (mappa: `hermes-agent-upstream`) · Kanban-tábla: `hermes-agent-upstream`
- Szálindex: [SZALAK.md](SZALAK.md) · Retrók: [RETRO/](RETRO/)

<!-- GEN:BEGIN tanulsagok -->
## Retrókból összegyűjtött tanulságok

_Generált (helyi LLM retrókból, deduplikálva, legújabb elöl; max. 40)._

- (még nincs retró)
<!-- GEN:END tanulsagok -->
