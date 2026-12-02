# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

webDiplomacy is a web-based Diplomacy game platform built with PHP and MySQL, featuring both classic web interfaces and a modern React-based frontend. The project supports multiple game variants and includes comprehensive game management, user authentication, and real-time communication features.

## Architecture

### Core Components

- **PHP Backend**: Main application logic written in PHP with MySQL database
- **React Frontend**: The game board, in `game-src/`, built with TypeScript, Redux Toolkit and Tailwind CSS. It builds to `/game/` and reads games from their public JSON files and `game/playercontext` (see `doc/gamedata/02-spec.md`). It replaced the `beta-src/` board on 2026-09-20; `/beta/` now redirects to `/game/`
- **Classic board (`board.php`)**: its JavaScript lives in `javascript/wd/` (plain scripts, namespace `wD`, documented in `doc/javascript.txt`) and reads the same files and `game/playercontext`. The press panel, live-update toasts and the "Legacy point and click" map UI option (a canvas map with click-to-order, `wD.CanvasBoard`) are there; the map image and drop-down order form remain for the "Dropdown menus" option
- **SSE Server**: Node.js server for real-time events in `sse-server/` directory
- **Game Engine**: Sophisticated adjudicator system in `gamemaster/` for processing game moves and rules
- **Variant System**: Extensible game variant framework in `variants/` directory

### Key Directories

- `objects/`: Core PHP classes (database, game, user, member objects)
- `gamemaster/`: Game processing engine and adjudicator logic
- `board/`: Game board display and interaction components
- `admin/`: Administrative interface and tools
- `variants/`: Different game variants (Classic, Modern, etc.)
- `lib/`: Shared utility libraries
- `locales/`: Internationalization files
- `game-src/`: React game board source code
- `sse-server/`: Server-sent events backend

## Development Commands

### PHP Backend
- **Setup**: Use Docker: `docker compose --profile core up -d` (add `--profile dev` for mailhog and phpmyadmin; `--profile reactdev` runs the board's hot-reload dev server). Profiles are documented at the top of `docker-compose.yml`
- **Database**: Install using `install/FullInstall/fullInstall.sql`
- **Configuration**: Copy `config.sample.php` to `config.php`
- **Dependencies**: Run `composer update` to install PHP dependencies

### React Frontend (game-src/)
- **Install**: `npm install`
- **Development**: `npm start` (starts dev server)
- **Build**: `npm run build` (outputs to `../game`; the script shells out to `php` and `md5sum`, so PHP must be on the PATH)
- **Test**: `npm test`; for one run of one file, `CI=true npm test -- src/tests/<file>` (add `-t '<name>'` to pick a test)
- **Lint**: Uses ESLint with Airbnb config
- In docker: `docker compose --profile build up game-build`

### SSE Server
- **Install**: `npm install` in `sse-server/`
- **Run**: `node server.js` from that directory (it reads `.env` from the working directory). On the
  live servers `gitpull.php` starts it and restarts it when `sse-server/` changes; its output goes to
  `../sse-server.log` and its pid to `../sse-server.pid`, beside the webroot.
- **It also runs the gamemaster**, calling `gamemaster.php` in a loop (see "The gamemaster driver" in
  `server.js`), which is what makes games process and `gamemaster/backgroundTasks.php` run. It replaced
  a `while true; do wget ...; done` shell script on a separate machine, so that the one supervised
  process covers everything. Set `GAMEMASTER_URL` (the site's public URL, not localhost) and
  `GAMEMASTER_SECRET` (matching `Config::$gameMasterSecret`) in `sse-server/.env`, which is not in git:
  `sample.env` has them, and the docker entrypoint fills them in, but an existing live `.env` needs them
  adding by hand or nothing will process. Every site drives its own gamemaster, so staging's `.env`
  points at staging; leave the URL empty only on an install that shouldn't process games at all.
- Because that loop now runs on the web server, a call to it no longer proves the site is reachable from
  outside. `Config::$gamemasterRequiresStatusCheckMinutes` puts that back: with it set, processing only
  happens while something outside the network is requesting `status.php`. Off by default.

## Deploying to Production

- Production pulls from the `production` branch, which mirrors `master`. To deploy:
  commit to `master`, `git push origin master`, then `git push origin master:production`.
- On each push a GitHub webhook calls `gitpull.php` on the production server, which runs
  `git pull`, rebuilds the React board if `game-src/` changed, restarts the SSE server if
  `sse-server/` changed (and starts it if it isn't running), and overlays
  `contrib/phpBB3-files/` onto the phpBB install (wiping its compiled cache) if those
  files changed.
- Including `[force-deploy]` in a pushed commit message (an empty commit works:
  `git commit --allow-empty -m "Redeploy [force-deploy]"`) forces the board rebuild, the SSE
  restart and the phpBB overlay even when the pull didn't touch those paths.
- To verify: fetch https://webdiplomacy.net/gitpull.txt — it holds the latest deploy run's
  full output and should end with `Deploy finished` and a timestamp. A board rebuild takes
  a few minutes, so refetch until the marker appears; any npm or copy errors show here.
- Manual/forced deploy (e.g. after a failed build): run `sudo -u www-data php gitpull.php FORCEALL`
  from the production webroot to force the board rebuild, the SSE restart and the phpBB overlay
  without new commits.

## Things that need reading several files to understand

- **Every page request is one REPEATABLE READ transaction** (`doc/locking.txt`, flagged as partly out
  of date). Pages see a frozen snapshot; code that UPDATEs must take care over row order to avoid
  deadlocks.
- **Variants** are not just data: each `variants/<Name>/variant.php` can override classes in
  `variants/<Name>/classes/` (e.g. the adjudicator, order and unit classes) so a variant can change
  behaviour anywhere. Read `doc/variants.txt` before touching one. Installing a variant runs its `install.php`.
- **Request flow**: pages include `header.php` (global setup, auth, DB, transaction), then use
  `lib/` static helpers (`libHTML`, `libAuth`, `libTime`...) and `objects/`. `board.php` plus `board/`
  renders a game; `ajax.php`/`api.php`/`api/` serve the other clients.
- **Game data for the React board** comes from public JSON files and `game/playercontext`, not from
  the PHP board pages. The format is specified in `doc/gamedata/02-spec.md`.
- **Gamemaster**: `gamemaster.php` plus `gamemaster/` processes games, and `backgroundTasks.php` does
  periodic housekeeping. It is driven by `sse-server/server.js`, not cron.
- **`doc/gotchas.txt`** lists schema and logic quirks. Notably, a member's final status has a priority
  (Defeated > Left > Survived/Drawn/Won), unit-placement orders store the territory in `toTerr` in
  `wD_Orders` but in `terr` in the moves archive, and during Diplomacy the map shown is the previous turn's.
- Other design notes: `doc/layout-code.txt`, `doc/layout-database.txt`, `doc/security.txt`.

## Database Schema

The system uses MySQL with a comprehensive schema including:
- `wD_Users`: User accounts and authentication
- `wD_Games`: Game instances and state
- `wD_Members`: Player participation in games
- `wD_Orders`: Game moves and orders
- `wD_Territories`: Map territories and unit positions

## Key Features

### Game Engine
- **Adjudicator**: Located in `gamemaster/adjudicator/` - handles move validation and conflict resolution
- **Order Processing**: Supports all Diplomacy order types (move, hold, support, convoy)
- **Phase Management**: Handles Spring, Fall, and Winter phases with builds/retreats
- **Variant Support**: Extensible system for different map variants

### User System
- **Authentication**: Supports local accounts, OAuth (Auth0), and SMS verification
- **Permissions**: Role-based system (User, Moderator, Admin)
- **Notifications**: Email and in-app notification system

### Real-time Features
- **SSE**: Server-sent events for live game updates
- **Chat**: Game-specific and global chat systems
- **Push Notifications**: Via SSE

## Testing

### DATC Testing
- Access `/datc.php` for Diplomacy Adjudicator Test Cases
- Batch testing available for comprehensive rule validation
- Test cases ensure adjudicator follows official Diplomacy rules

### Frontend Testing
- React Testing Library setup in `game-src/`
- Run `npm test` for component testing

## Configuration

### Main Config (`config.php`)
- Database connection settings
- Security secrets (salt, jsonSecret, gameMasterSecret)
- Email configuration
- Cache settings (Redis)
- Debug mode settings

### Environment-specific
- Development: Use Docker setup with `config.sample.php`
- Production: Requires proper security configuration and SSL

## Game Variants

The system supports multiple Diplomacy variants:
- **Classic**: Standard 7-player Diplomacy
- **Modern**: Updated map with modern countries
- **Colonial**: Historical colonial powers
- **World**: Global map variant
- **Custom variants**: Extensible system for new maps

Each variant in `variants/` includes:
- Map data and rendering
- Custom rules and adjudication
- UI modifications
- Installation scripts

## Security Considerations

- All user input is sanitized and validated
- Database uses prepared statements
- Session management with secure tokens
- Admin functions require proper authentication
- Error logs and order logs must be protected from web access

## Development Tips

- Use Docker for consistent development environment
- Follow existing PHP coding conventions
- React frontend uses TypeScript - maintain type safety
- Test moves using DATC test cases
- Use maintenance mode during development/testing
- Monitor game processing with gamemaster status indicators