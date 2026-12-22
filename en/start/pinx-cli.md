# Pinx CLI (single-app projects)

[← Back to index](../README.md)

**[Pinx CLI](https://github.com/pinoox/pinx-cli)** is the developer CLI for **single-app** Pinoox projects — scaffold, run, migrate, build, and ship `.pinx` packages without touching a multi-app manager.

It is built on `pinoox/pincore` and the `pinoox/app` template. Your project root **is** the app: one `app.php`, one package, one workflow.

> For classic multi-app platform installs, use [`php pinoox`](./cli-reference.md) instead.

---

## Quick start

Install Pinx once, create a new app, run it:

```bash
composer global require pinoox/pinx-cli

pinx new my-shop              # suggests com_my_shop — confirm or edit in the wizard
cd my-shop
cp .env.example .env          # set DB_* if you use a database
pinx setup                    # migrate platform + app, run seeders
pinx dev                      # http://127.0.0.1:8000
```

Add Composer's global `bin` to your `PATH` if `pinx` is not found:

- Linux / macOS: `~/.composer/vendor/bin` or `~/.config/composer/vendor/bin`
- Windows: `%APPDATA%\Composer\vendor\bin`

| Step | What it does |
|------|--------------|
| `composer global require` | Installs the `pinx` command on your machine |
| `pinx new my-shop` | Scaffolds from `pinoox/app`; wizard suggests a 3-part package (e.g. `com_my_shop`) |
| `.env` | Database and project paths — copy from `.env.example` |
| `pinx setup` | One-shot: platform migrations → app migrations → seeders |
| `pinx dev` | PHP serve + Vite HMR when a frontend stack is configured; open the **PHP URL** in the terminal output |

Package names follow `com_{vendor}_{name}` — e.g. `com_acme_shop`, `ir_yekdo_app`. Already inside an empty folder? Use `pinx init` instead of `pinx new`.

**Optional check before `setup`:** `pinx doctor` reports PHP, layout, env, DB, and build readiness.

---

## Alternative: `composer create-project`

No global install — the template ships with `bin/pinx` inside the project:

```bash
composer create-project pinoox/app my-shop
cd my-shop
cp .env.example .env
pinx setup
pinx dev
```

---

## What makes single-app different

Classic Pinoox installs keep many apps under `apps/` and pick one at runtime. **Single-app** flattens that:

- `app.php` at the project root holds package identity and pinx settings
- `Controller/`, `Model/`, `routes/`, `theme/` live at the root — not inside `apps/{package}/`
- `platform/` holds local routing and launcher config (excluded from `.pinx` builds)
- Pinx always targets **your** app — no package picker, no manager UI

```
my-shop/                    ← project root = app root
├── app.php                 ← package, version, pinx.sign, frontend.stack
├── Controller/ Model/ routes/ theme/
├── platform/               ← dev host + deploy layer (local only)
├── bin/pinx                ← project-local CLI entry
└── vendor/pinoox/pincore   ← framework
```

---

## Installation options

| Where | How | When to use |
|-------|-----|-------------|
| **Global** | `composer global require pinoox/pinx-cli` | Recommended — `pinx new` and `pinx init` from anywhere |
| **Per project** | Shipped as `bin/pinx` in `pinoox/app` | After `composer create-project` — no global install needed |

```bash
pinx -v          # CLI version (e.g. pinx-cli 1.1.7)
pinx list        # grouped command overview
pinx help setup  # detail for one command
```

---

## Day-to-day workflow

```bash
pinx dev                    # PHP + Vite HMR (forwards to pincore dev)
pinx dev --network          # bind PHP + Vite on LAN
pinx dev --no-frontend      # PHP serve only — built manifest assets (no HMR)
pinx dev --open             # open browser (--no-frontend only)

pinx migrate                # run app migrations (--platform runs platform first)
pinx migrate:st             # migration status
pinx migrate:cr add_email_to_users

pinx make controller ProductController
pinx make model ProductModel
pinx make migration add_email_to_users
pinx make portal ShopService

pinx routes                 # list named actions (--validate, --json)
pinx test                   # run app tests (Pest)
```

**Frontend** (when `theme/` uses Vue/React + Vite):

```bash
pinx fe:info                # stack, npm scripts, paths
pinx fe:i                   # npm install
pinx fe:d                   # PHP + Vite HMR (same as pinx dev with frontend stack)
pinx fe:w                   # watch — rebuild production assets on save
pinx fe:b                   # production build
pinx fe:sc --stack=vue      # scaffold starter files
```

Open the **PHP URL** printed by `pinx dev` or `pinx fe:d` — not the Vite port. See [Frontend & Vite](../basic/frontend-vite.md) and [@pinooxhq/vite-plugin](../basic/vite-plugin.md).

Use **bun** instead of npm for Vite HMR: set `PINOOX_JS_PACKAGE_MANAGER=bun` in project `.env` (see [package manager](../basic/frontend-vite.md)).

**Dependencies:**

```bash
pinx deps:st                # Composer + npm status
pinx deps:i                 # install all
pinx deps:up                # update all
```

Scopes, options (`--composer-only`, `--all-themes`, `--plain`, …), and troubleshooting: [Dependencies CLI (`deps`)](./deps-cli.md).

App-to-app requirements (`depends` / `use_app()`) are separate — see [App dependencies](./app-depends.md). Pinx install validates required `depends` before extract.
**Pinker** (build cache):

```bash
pinx pinker:st              # cache vs source
pinx pinker:rb              # rebuild
pinx pinker:df              # diff
```


---

## Zero-Config external app integration (Cross-App Development)

When developing multi-app ecosystem modules (such as an SMS gateway `com_pinoox_sms`, payment gateways, or auth providers) alongside a single-app host (such as `com_pinoox_panda`), you can link external apps directly into your development environment without reinstallation:

```bash
# Link an app from your local platform or external folder
pinx app:link /path/to/platform/apps/com_pinoox_sms --route=/sms

# Or via short alias:
pinx link ../platform/apps/com_pinoox_sms
```

### What `pinx app:link` does automatically:
1. Creates a symbolic link under `apps/{package}` pointing to your working source tree.
2. Registers the package in `platform/apps.config.php`.
3. Activates **PSR-4 autoloading** (`App\{package}\...`) immediately through Pinoox `AppEngine`.
4. Optionally mounts a URL route prefix in `platform/app-router.config.php` when `--route=/path` is supplied.
5. Invalidates and rebuilds Pinker discovery cache.

### Cross-database isolation (Dual Database Setup):
If the linked guest app already has its own tables in a platform database (e.g., `pinoox_platform`), you **do not** need to run its migrations or duplicate its tables in the host app's database.

Simply create an `.env` file inside the linked app's folder (`apps/{package}/.env`):
```env
DB_DRIVER=mysql
DB_HOST=127.0.0.1
DB_PORT=8889
DB_DATABASE=pinoox_platform
DB_USERNAME=root
DB_PASSWORD=root
DB_PREFIX=sms_
```

Pinoox `AppEnvBridge` and `AppDatabaseResolver` automatically isolate all database queries made by the guest app to its dedicated database, keeping the host database clean.

### Target package migrations:
If you do want to run or inspect migrations for a linked guest app in the local database:
```bash
pinx migrate:status com_pinoox_sms
pinx migrate com_pinoox_sms
pinx migrate:rollback com_pinoox_sms
```

### Unlinking an app:
```bash
pinx app:unlink com_pinoox_sms
```

---

## Service Discovery in Multi-App Development (`pinx dev`)

In multi-app microservice setups or when developing multiple single-app Pinoox projects (such as a shop `com_pinoox_panda` and a payment service `com_pinoox_pay`) across separate folders, **there is no need for `apps.config.php` or manual symlinking**.

Simply start each app in its own terminal with `pinx dev` on distinct ports:

```bash
# In payment app folder (port 8001)
cd /path/to/pay
pinx dev --port=8001

# In shop app folder (port 8002)
cd /path/to/panda
pinx dev --port=8002
```

### How It Works:
1. **Global App Registry (`AppDevRegistry`):** Whenever a dev server starts, Pinoox automatically registers the app instance (package name, port, origin URL, and filesystem root) in the global user registry (`~/.pinoox/dev_apps.json`).
2. **Dynamic In-Memory Mounting (`AppEngine`):** When code in the shop app queries `App::exists('com_pinoox_pay')`, `AppEngine::path('com_pinoox_pay')`, or `App::meeting('com_pinoox_pay', ...)`, Pinoox discovers the live server and mounts it temporarily in memory without touching any configuration file on disk.
3. **Smart Cross-App URLs:** Calling `url('@com_pinoox_pay/checkout')` inside the shop app resolves to `http://127.0.0.1:8001/checkout`.
4. **Local Sources Take Precedence:** If a package is already installed locally under `apps/` or declared in `apps.config.php`, local files are preserved and never overridden.
5. **Self-Package Protection:** The currently running app will never register itself as an external service.
6. **Automatic Cleanup:** When a dev server stops (e.g. via `Ctrl+C`), its entry is removed from the registry.

---

## Multi-App Workspace Commands (`pinx ws:*`)

When you keep multiple related Pinoox apps side-by-side in one folder (or inside a platform's `apps/` directory), `pinx` automatically detects the workspace and lets you inspect or run commands across all apps in topological `depends` order:

```bash
# List all apps in the workspace with version, frontend stack, depends, and transport
pinx ws:ls
pinx workspace:list --json

# Inspect dependency graph, topological order, missing/circular dependencies, and transport links
pinx ws:deps
pinx workspace:deps --json

# Run a command across all (or selected) apps in dependency order
pinx ws:run test
pinx ws:run --dry-run migrate
pinx ws:run --apps=com_app_a,com_app_b --reverse --shell -- git status -s
pinx ws:run --shell --theme -- pnpm build

# Sync Single-App infrastructure, sibling app links, shared env, and local gateway runtime
pinx ws:sync

# Start multiple related Single-Apps together
pinx ws:dev
pinx ws:dev --apps=com_acme_account,com_acme_developer,com_acme_market
pinx ws:dev --apps=com_acme_account,com_acme_developer,com_acme_market --install
pinx ws:dev --mode=ports --apps=com_acme_account,com_acme_market
pinx ws:dev --no-frontend
pinx ws:dev --verbose-vite
```

Place a central **`pinx.workspace.json`** in the workspace root to declare the workspace structure, shared dev env, mount routes, and per-app ports:

```json
{
  "name": "my-ecosystem",
  "mode": "gateway",
  "host": "127.0.0.1",
  "port": 8000,
  "shared_env": {
    "APP_ENV": "development",
    "DB_CONNECTION": "devdb"
  },
  "apps": {
    "com_acme_hub": { "path": "com_acme_hub", "route": "/", "port": 8001, "vite_port": 5171 },
    "com_acme_account": { "path": "com_acme_account", "route": "/account", "port": 8002, "vite_port": 5172 },
    "com_acme_market": { "path": "com_acme_market", "route": "/market", "port": 8003, "vite_port": 5173 }
  }
}
```

- **`gateway` mode (recommended for shared-auth ecosystems):** runs one shared PHP server on `http://127.0.0.1:8000` routing every app by `route` (`/`, `/account`, `/market`) plus parallel Vite HMR for selected apps — same-origin cookies, `localStorage`, and relative URLs like `/account/login` work with zero CORS/proxy setup.
- **`ports` mode (`--mode=ports`):** runs each selected app on its own `port` (`8001`, `8002`, `8003`) with `AppDevRegistry` service discovery.

Single-app and platform shorthands (`pinx migrate:st`, `pinx fe:b`, `pinx fe:i`, `pinx fe:dev:apps`, `pinx dr`, `pinx app:deps`) also forward seamlessly to `php pinoox` when run inside a platform tree.

---

## Pinx Inspector

When `pinoox/pinx-inspector` is installed in `require-dev`, `pinx dev` exposes a local dashboard on the same server:

```bash
pinx dev
# http://127.0.0.1:8000/~inspector
```

Inspector is local-only and helps you view routes, database connections, tables, migrations, logs, config, language files, schedules, Pinker cache, and build readiness.

Disable it when needed:

```bash
pinx dev --no-inspector
```

Run it directly:

```bash
pinx inspector
```

---

## Ship to production

Build a `.pinx` package, then install it on a **Pinoox platform** host.

**Manual:** `pinx build` → upload via Manager → Applications.

**Pinroll (recommended):** ships **only this app’s `.pinx`** — not the whole project. See [Deploy a Pinx app](../deploy/pinx.md).

```bash
composer require --dev pinoox/pinroll
pinx pinroll:init
pinx connect --via=ftp      # or: pinx kit
pinx deploy                 # fe:build + pinx:build → upload → install/update apps/{package}/
```

Do **not** use `pinx deploy --full` for day-to-day app updates (that also ships a platform zip).

```bash
pinx build                  # → export/*.pinx (local only)
pinx build -o /tmp/shop.pinx
pinx release --bump=patch   # bump version in app.php + build
pinx release --sign         # sign when key is configured in app.php → pinx.sign
```

`pinx build` applies sensible defaults (excludes `vendor/`, `bin/`, `.env`, `platform/`, dev tooling). Override in `app.php` only when needed:

```php
'build' => [
    'exclude' => ['my-private-notes/'],
    'composer' => false,
],
'pinx' => [
    'sign' => [
        'enabled' => false,
        'key' => null,
        'key_id' => null,
    ],
],
```

---

## `pinx doctor`

Doctor runs a structured diagnostic and suggests fix commands when something fails:

| Group | Checks |
|-------|--------|
| **Project** | `app.php`, package identity, `platform/` layout |
| **Runtime** | PHP version (≥ 8.2), extensions, writable paths |
| **Dependencies** | Composer vendor, optional Node/npm |
| **Environment** | `.env` presence and key variables |
| **Database** | Connection (skippable with `--skip-db`) |
| **Frontend** | Theme stack, `package.json` (skippable with `--skip-frontend`) |
| **Build** | Export readiness, icon, version fields |

```bash
pinx doctor
pinx doctor --skip-db
pinx doctor --json          # CI-friendly report
pinx doctor --no-fixes      # hide suggested commands
```

---

## Command reference

Run `pinx list` for a sectioned overview. Shorthand aliases appear in brackets.

### Project

| Command | Aliases | Description |
|---------|---------|-------------|
| `new` | — | Scaffold from `pinoox/app` (wizard or flags) |
| `init` | — | Initialize the current directory (`--force` to overwrite) |
| `setup` | — | DB: migrate platform + app, then seed |
| `doctor` | `dr` | Health check — `--json`, `--skip-db`, `--skip-frontend` |
| `info` | `inf` | Show metadata from `app.php` |
| `app:link <source> [package]` | `link` | Symlink and register an external app for local integration (`--route`, `--force`) |
| `app:unlink <package>` | `unlink` | Unlink and deregister an external app (`--keep-routes`) |

### Development

| Command | Description |
|---------|-------------|
| `dev` | PHP + Vite HMR when `frontend.stack` is vue/react/vite; `--no-frontend` for manifest-only serve |

### Database

| Command | Aliases | Description |
|---------|---------|-------------|
| `migrate:run [package]` | `migrate` | Run app migrations for current or linked package (`--platform`, `--fresh`, `--refresh`, `--reset`, `--devdb`) |
| `migrate:status [package]` | `migrate:st` | Migration status for current or linked package |
| `migrate:rollback [package]` | `migrate:rb` | Rollback last batch for current or linked package (`--step`, `--all`, `--ignore-fk`) |
| `migrate:create <name>` | `migrate:cr` | Create migration file (`--create`, `--table`) |
| `migrate:platform` | `migrate:pl` | Platform migrations only |
| `seeder:run` | `seed` | Run seeders (`-c` file basename) |

### Patches

| Command | Aliases | Description |
|---------|---------|-------------|
| `patch:run` | `patch` | Run pending patches |
| `patch:status` | `patch:st` | Patch status |
| `patch:rollback` | `patch:rb` | Rollback last patch batch |

### Build & release

| Command | Aliases | Description |
|---------|---------|-------------|
| `build` | `bld` | Build `.pinx` package |
| `release` | `rel` | Version bump + build (`--bump`, `--sign`) |
| `pinroll:init` | — | Scaffold `.pinoox/pinroll.config.php` |
| `connect` | `pinroll:connect` | Connect host / PinGate |
| `kit` | `pinroll:kit` | PinGate zip for File Manager |
| `pinroll:check` | `deploy:check` | Verify host + PinGate |
| `deploy` | `pinroll:deploy` | Build this app’s `.pinx`, upload, install/update |
| `provision` | `pinroll:provision` | Blank-host platform install (once) |
| `logs` | `pinroll:logs`, `log` | Inspect or list host/local logs (`--json` for Agents, `-f`, `-l`) |

### Scaffolding

| Command | Aliases | Description |
|---------|---------|-------------|
| `make <type> <name>` | `mk` | controller, model, migration, patch, portal, form-request, seeder, test |

### Routes

| Command | Description |
|---------|-------------|
| `route:actions` / `routes` | List named actions (`--validate`, `--json`) |

### Dependencies

| Command | Aliases | Description |
|---------|---------|-------------|
| `deps:status` | `deps:st` | Composer + npm status |
| `deps:install` | `deps:i` | Install dependencies |
| `deps:update` | `deps:up` | Update dependencies |

### Frontend

| Command | Aliases | Description |
|---------|---------|-------------|
| `fe:info` | `fe:inf` | Theme stack and npm scripts |
| `fe:install` | `fe:i` | npm install |
| `fe:build` | `fe:b` | Production build |
| `fe:dev` | `fe:d` | PHP + Vite HMR |
| `fe:watch` | `fe:w` | Rebuild on save (no HMR) |
| `fe:scaffold` | `fe:sc` | Starter files (`--stack=vue\|react\|twig`) |

### Schedule

| Command | Aliases | Description |
|---------|---------|-------------|
| `schedule:list` | `sched:ls` | List cron tasks from `schedule.php` |
| `schedule:run` | `sched:run` | Run due tasks (`--dry-run`) |

### Files

| Command | Aliases | Description |
|---------|---------|-------------|
| `file:list` | `files` | List uploaded files |
| `file:show` | — | File metadata |
| `file:update` | — | Update metadata or access |
| `file:delete` | `file:remove` | Delete record and/or storage |
| `file:purge` | `file:cleanup` | Bulk cleanup |

### Pinion (resumable uploads)

Forwarded to `php pinoox pinion:*` — manage temp chunked upload sessions.

| Command | Description |
|---------|-------------|
| `pinion:list` | List sessions (`--status`, `--json`) |
| `pinion:info {upload_id}` | Session detail |
| `pinion:clean` | Remove expired sessions (`--abort={id}`) |

```bash
pinx pinion:list --status=pending
pinx pinion:info {upload_id} --json
```

See [Pinion protocol](../advanced/pinion.md).

### Pinker

| Command | Aliases | Description |
|---------|---------|-------------|
| `pinker:status` | `pinker:st` | Cache vs source |
| `pinker:rebuild` | `pinker:rb` | Rebuild cache |
| `pinker:diff` | `pinker:df` | Show differences |
| `pinker:clear` | `pinker:cl` | Clear cache |
| `pinker:overrides` | `pinker:ov` | List overrides |

### Quality & docs

| Command | Description |
|---------|-------------|
| `test` / `pest` | Run app tests (`--unit`, `--feature`) |
| `api:docs` | REST API documentation |
| `graphql:docs` | GraphQL schema documentation |

### Meta

| Command | Aliases | Description |
|---------|---------|-------------|
| `list` | — | Grouped command overview |
| `version` | `ver` | CLI version |

---

## App detection

Pinx walks up from the current working directory until it finds a valid single-app project:

1. `app.php` exists and returns an array with a non-empty `package` key
2. `pinoox/pincore` is required in `composer.json`, or `vendor/pinoox/pincore` is present

Override the detected package with environment variables:

| Variable | Purpose |
|----------|---------|
| `PINX_PACKAGE` | Force CLI target package |
| `PINOOX_DEV_APP` | Alias for `PINX_PACKAGE` |
| `PINX_DEV=1` | Dev mode (set automatically by pinx when delegating to pincore) |

---

## Requirements

- **PHP** ≥ 8.2 with extensions required by `pinoox/pincore`
- **Composer** 2.x
- **Node.js** + npm — only when using Vite/Vue/React frontends
- **Database** — MySQL/MariaDB or whatever your `.env` configures (optional for static/Twig-only apps)

---

## Related docs

- [Deploy a Pinx app](../deploy/pinx.md)
- [Pinroll — release & deploy](../deploy/pinroll.md)
- [Frontend & Vite](../basic/frontend-vite.md)
- [@pinooxhq/vite-plugin](../basic/vite-plugin.md)
- [Installing Pinoox](./installing-pinoox.md)
- [Pinoox CLI reference (multi-app)](./cli-reference.md)
- [Your first app](./your-first-app.md)
- [app.php manifest](./app-manifest.md)

---

[← Back to index](../README.md)
