# sfCode — Salesforce Tic-Tac-Toe

A Salesforce DX project that implements Tic-Tac-Toe using Lightning Web Components (LWC), Apex, custom objects, and Platform Events. It includes a local two-player game and a multiplayer experience for Salesforce users in the same org.

## Features

- **Local play:** Take turns playing X and O in the same component, detect wins and draws, and reset the game or scoreboard.
- **Multiplayer:** Search for other active Salesforce users, send game invitations, accept invitations, and resume pending or active games from the lobby.
- **Server-side game logic:** Validate moves and turn order in Apex, record moves, and persist game state in Salesforce.
- **Live updates:** Publish game events and subscribe to them through the Lightning EMP API to refresh the lobby and game view.
- **Player statistics:** Store wins, losses, and draws, calculate win percentages, and display a leaderboard ranked by wins and then win percentage.

## Technology

| Technology | Purpose |
| --- | --- |
| Lightning Web Components | Game board, lobby, multiplayer view, scoreboard, and statistics |
| Apex | Game engine, session orchestration, player search, events, and statistics |
| Salesforce custom objects | Persistent game sessions, moves, and player records |
| Salesforce Platform Events | Notifications for invitations, game starts, moves, and game completion |
| Jest, ESLint, Prettier | LWC tests, linting, and formatting |

The project source API version is **62.0**, as configured in [sfdx-project.json](sfdx-project.json). Individual component and class metadata also use API version 58.0.

## Getting started

### Prerequisites

- A Salesforce account and a Dev Hub-enabled org with permission to create scratch orgs.
- [Salesforce CLI](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_intro.htm) (`sf`).
- Node.js and npm for the JavaScript development tools. Use a supported Node.js release compatible with the dependencies in [package-lock.json](package-lock.json); the project does not pin an exact Node.js version.
- Git.

A desktop Lightning Experience session is recommended for multiplayer because the components use `lightning/empApi`. To try multiplayer, prepare two active Salesforce users with the required access in the same org.

### 1. Clone and install development dependencies

```bash
git clone https://github.com/abarthel11/sfCode.git
cd sfCode
npm ci
```

The npm dependencies provide development tooling rather than a standalone web server. Run these commands from the repository root.

### 2. Authorize a Dev Hub and create a scratch org

```bash
sf org login web --alias sfcode-devhub --set-default-dev-hub

sf org create scratch \
  --definition-file config/project-scratch-def.json \
  --target-dev-hub sfcode-devhub \
  --alias sfcode-dev \
  --set-default
```

The repository includes a [Developer Edition scratch org definition](config/project-scratch-def.json). The aliases above are examples for your CLI session.

### 3. Deploy the Salesforce metadata

```bash
sf project deploy start --source-dir force-app --target-org sfcode-dev
sf org open --target-org sfcode-dev
```

### 4. Configure access and open the game

1. In Salesforce **Setup**, locate the permission set group **TicTacToe Complete Access Group** (`TicTacToeCompleteAccess`).
2. Assign it to the users who should have access to the multiplayer demo. The group includes Apex class access and custom object/Platform Event access.
3. Review and configure field-level access, record sharing, and any additional permissions required by the target org. The supplied object permissions are broad (including delete and view-all access for game records); review them before using the application outside a development environment.
4. Open **Lightning App Builder** and create or edit an App Page or Home Page. Add **Tic Tac Toe Game** (`ticTacToeApp`), save, and activate the page.
5. Open the page as a permitted user. Search for an opponent using at least three characters of their name or email, select the opponent, and send an invitation. The other user opens the game from the lobby and accepts the invitation.

For local play, add the standalone `ticTacToe` component instead; it keeps its game state and scoreboard in the browser for that component session and does not require a multiplayer session.

The repository does not include a preconfigured Lightning page or app navigation for the game, so page placement and activation are manual setup steps.

## Architecture

### Lightning Web Components

| Component | Role |
| --- | --- |
| [`ticTacToeApp`](force-app/main/default/lwc/ticTacToeApp) | Switches between the multiplayer lobby and an active game. |
| [`ticTacToeLobby`](force-app/main/default/lwc/ticTacToeLobby) | Finds opponents, creates invitations, and lists pending or active games. |
| [`multiplayerTicTacToe`](force-app/main/default/lwc/multiplayerTicTacToe) | Displays a persisted game, submits moves, accepts invitations, and refreshes on events. |
| [`ticTacToe`](force-app/main/default/lwc/ticTacToe) | Standalone two-player game with an in-memory scoreboard. |
| `ticTacToeBoard`, `ticTacToeCell`, `ticTacToeGameStatus`, `ticTacToeScoreboard` | Reusable board, cell, status, and score UI components. |
| `ticTacToePlayerStats`, `ticTacToeLeaderboard` | Statistics and ranking views backed by Apex. |

### Apex services

| Class | Responsibility |
| --- | --- |
| [`TicTacToeGameEngine`](force-app/main/default/classes/TicTacToeGameEngine.cls) | Validates cell positions, applies moves, detects wins and draws, and serializes board state. |
| [`TicTacToeGameService`](force-app/main/default/classes/TicTacToeGameService.cls) | Manages invitations, game sessions, turn validation, moves, and completion. |
| [`TicTacToeEventService`](force-app/main/default/classes/TicTacToeEventService.cls) | Publishes game lifecycle events. |
| [`TicTacToeStatisticsService`](force-app/main/default/classes/TicTacToeStatisticsService.cls) | Maintains player results and queries statistics and the leaderboard. |
| [`TicTacToeUserSearchService`](force-app/main/default/classes/TicTacToeUserSearchService.cls) | Searches active users by name or email, excluding the current user. |

### Data model and event flow

| Salesforce API name | Purpose |
| --- | --- |
| `Game_Session__c` | Players, board state, current turn, game status, winner, and winning line. |
| `Game_Move__c` | Player, symbol, cell position, move number, and related session. |
| `Player_Statistics__c` | Per-user game totals, wins, losses, draws, and win percentage. |
| `Game_Move_Event__e` | High-volume Platform Event carrying the session ID, player ID, event type, and cell position. |

A multiplayer session begins in `Pending` status, changes to `In Progress` after the invited player accepts, and becomes `Completed` when a win or draw is recorded.

A move flows through the following components:

```mermaid
flowchart LR
    A["LWC game view"] -->|"Submit move"| B["TicTacToeGameService"]
    B --> C["TicTacToeGameEngine"]
    B --> D["Game Session and Move records"]
    B --> E["Platform Event"]
    E -->|"EMP API subscription"| F["Connected game views"]
    F -->|"refreshApex"| B
```

The event is published after commit; subscribed game components refresh their Apex data when they receive a matching session event.

## Development and testing

The following scripts are defined in [package.json](package.json).

| Command | Purpose |
| --- | --- |
| `npm run lint` | Lint Aura and LWC JavaScript. |
| `npm test` | Run LWC Jest tests with coverage. |
| `npm run test:unit` | Run LWC Jest tests without the explicit coverage flag. |
| `npm run test:unit:watch` | Run LWC tests in watch mode. |
| `npm run test:unit:debug` | Debug LWC unit tests. |
| `npm run prettier:verify` | Check formatting. |
| `npm run prettier` | Format supported files in place. |
| `npm run test:apex -- --target-org sfcode-dev` | Run Apex tests against the deployed scratch org and report coverage. |

To run the standalone game test file:

```bash
npm run test:unit -- force-app/main/default/lwc/ticTacToe/__tests__/ticTacToe.test.js
```

LWC tests are colocated in component `__tests__` directories. Apex tests cover the game engine, game service, and statistics service in [`classes/`](force-app/main/default/classes/). Exact coverage and passing status depend on executing the tests in your environment.

## Repository layout

```text
sfCode/
├── config/
│   └── project-scratch-def.json
├── force-app/main/default/
│   ├── classes/               # Apex services and tests
│   ├── lwc/                   # Lightning Web Components and Jest tests
│   ├── objects/               # Custom objects, fields and Platform Event
│   ├── permissionsets/        # Application access
│   ├── permissionsetgroups/
│   └── package.xml
├── scripts/
│   ├── apex/                  # Anonymous Apex example
│   └── soql/                  # SOQL example
├── jest.config.js
├── package.json
├── package-lock.json
└── sfdx-project.json
```

## Further reading

- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)
- [Create scratch orgs](https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-scratch-orgs-create.html)
- [Configure Lightning components for App Builder](https://developer.salesforce.com/docs/platform/lwc/guide/use-config-for-app-builder)
- [Salesforce Extensions for VS Code](https://developer.salesforce.com/tools/vscode/)
