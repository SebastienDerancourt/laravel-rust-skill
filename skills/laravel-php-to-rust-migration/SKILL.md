---
name: laravel-php-to-rust-migration
description: Migrate a Laravel PHP application to Laravel Rust (beta, Dec 2026) incrementally and verifiably - inventory, scaffold, schema, models, routes, jobs, HTTP parity tests. Use when the user wants to port, migrate, convert or rewrite a Laravel PHP app (or part of it) to Laravel Rust.
---

# Laravel PHP → Laravel Rust migration

Laravel Rust (crate `laravel-rust`, library name `laravel`) is a separate framework, released as a **beta on December 1, 2026**. There is **no official automatic converter**. This skill makes the migration reliable not by translating line by line, but by enforcing: (1) a single source of truth for syntax, (2) a strict migration order, (3) proof of behavioral parity at every step.

## Non-negotiable rules

1. **Never invent Laravel Rust syntax.** The API is in beta and may change before 1.0. Before writing code for any area (models, validation, queues…), read in this order:
   - `AGENTS.md` and `.agents/skills/*` generated in the Rust project (official skills: `writing-laravel-rust-apps`, `database-and-models`, `validation-and-input`, `auth-and-authorization`, `queues-and-workflows`, `inertia-frontend`, `testing-laravel-rust-apps`);
   - the docs at `https://laravel.com/rust/docs/<page>` (routing, validation, models, model-relationships, schema, migrations, database, queues, workflows, mail, broadcasting, inertia, views, testing, tasks, feature-flags, social-login);
   - the crate source (`~/.cargo/registry/src/*/laravel-*`) as a last resort.
   If these sources contradict the mapping table below, **the sources win**.
2. **Never modify or delete the PHP app.** The Rust project lives in a sibling folder (`<app>-rust/`). The PHP app remains the reference oracle.
3. **One unit at a time, green before the next.** A unit = one model, one route group, one job, etc. It is only "done" when `cargo build`, `cargo clippy -- -D warnings`, `cargo test` and the parity tests all pass.
4. **The compiler is an ally, not an obstacle.** Never silence an error with `unwrap()`, `unsafe`, `#[allow(...)]`, `todo!()`, or by widening an authorization (`anyone`) just to make it compile. If an error reveals a flaw in the PHP code (missing authorization, N+1, unhandled nullable field), record it in the ledger.
5. **Never mark anything as migrated without proof.** Every "it works" claim cites the test command that proved it.

## Phase 0 — Inventory and feasibility (mandatory, before any code)

Produce `MIGRATION.md` at the root of the Rust project, using:

```bash
# from the PHP app
php artisan --version
php artisan route:list --json > ../<app>-rust/.migration/routes.json
php artisan model:show <Model> --json   # for every model in app/Models
php artisan schema:dump                  # or mysqldump/pg_dump --schema-only
composer show --direct --format=json > ../<app>-rust/.migration/packages.json
find app -name '*.php' | xargs wc -l | sort -n | tail -30
```

Classify every Composer package and feature:

| Status | Examples | Action |
|---|---|---|
| ✅ Native in Laravel Rust | routing, Eloquent-like ORM, validation, queues, mail (Resend/SES), broadcasting/Reverb, Inertia (React/Vue/Svelte), social login, feature flags, OpenTelemetry | migrate |
| ⚠️ Different | Blade views → **Jinja** templates; FormRequest → `#[laravel::input]` struct; casts/accessors → Rust types | rewrite |
| 📦 Rust port available | `spatie/laravel-medialibrary` → [`spatie-laravel-medialibrary`](https://spatie.be/docs/laravel-medialibrary-rust/v1/installation-setup), `spatie/laravel-permission` → [`spatie-laravel-permission`](https://spatie.be/docs/laravel-permission-rust/v1/installation-laravel) | verify compatibility for each package |
| ⛔ Blocker (no known equivalent yet) | **Livewire, Filament, Nova**, any PHP-only package | keep in PHP, replace with a Rust crate, or rewrite — **human decision** |

For each candidate port, record the Composer package and Rust crate in `MIGRATION.md`. Check the crate release’s `laravel-rust` version requirement against the target app and compare the features the PHP code uses with the port’s documentation. Record any version conflict or missing feature as a blocker for the affected unit.

**Stop point:** if blockers exist, present the list to the user with 3 options (partial strangler, rewrite, wait) and wait for their decision. Default recommendation, in line with Laravel's own advice: migrate the hottest parts first (APIs, heavy jobs) and keep the rest in PHP, with both apps sharing the same database.

## Phase 1 — Scaffold

Requirements: Rust ≥ 1.99, Node.js LTS, Git.

```bash
laravel --version        # must start with "Laravel CLI" (otherwise Herd / the old Composer installer shadows the binary: fix PATH, ~/.laravel/bin)
laravel new <app>-rust --rust
cd <app>-rust
```

- Pick the database driver via the Cargo feature in `Cargo.toml` (PostgreSQL by default; SQLite/MySQL via feature) to **match the PHP database**.
- If several Rust apps run on the machine: set a per-app `CARGO_BUILD_BUILD_DIR` (the shared cache in `.cargo/config.toml` causes conflicts).
- Read `AGENTS.md` and every `.agents/skills/` file **now**, before Phase 2.
- Initial commit: `git init && git add . && git commit -m "scaffold"`. Commit after each green unit.

## Phase 2 — Database (the foundation for everything else)

Goal: a schema **identical** to the PHP app's, so both apps can share the database.

1. Rewrite migrations in `database/migrations/` with the Rust schema builder. Recommended for an existing app: **a single baseline migration** reproducing the current schema (from the dump), rather than replaying the PHP history. Rust migrations are **forward-only** (no `down`).
2. Framework tables (queues, cache, feature flags, workflows): `laravel::queue::tables!()`. Make sure they don't collide with Laravel PHP's `jobs`/`cache` tables if the database is shared.
3. **Proof:** run `laravel migrate` on an empty database, dump its schema, and diff it against the PHP dump (after normalizing ordering). Only framework tables may differ. Record every discrepancy.

## Phase 3 — Code migration order

Migrate in this order (each step depends on the previous ones):

1. Models + relationships
2. Policies / authorization
3. Inputs (FormRequest → validated structs)
4. Routes + handlers (controllers)
5. Jobs, events, listeners, broadcasting
6. Mail / notifications
7. Views (Blade → Jinja) or Inertia pages (the Inertia frontend carries over almost unchanged)
8. Console commands, scheduling, custom middleware

### Mapping table (starting point — always verify in the docs)

| Laravel PHP | Laravel Rust |
|---|---|
| `class Post extends Model` | `#[model]` struct with typed fields; nullable columns → `Option<T>` |
| `belongsTo` / `hasMany` | `#[belongs_to]` / `#[has_many]` |
| `$casts` enum / json / value object | `db::Enum`, `db::Json`, `db::Embed` |
| `where('votes', '>', 1)` (strings) | typed fields `Post::votes`, combinable with `&`, `\|`, `!`; every chain ends with `.await?` |
| lazy loading `$post->user` | **no lazy loading**: explicit `with(...)` required |
| raw `DB::select(...)` | `db::query!` (captures `{var}`, `{...list}` → bound parameters) |
| `$fillable` + `Post::create($request->validated())` | `#[laravel::input(fills = Post)]` then `create!(Post { ..input })` |
| `FormRequest::rules()` | fields annotated `#[validate(required, min_length(3), ...)]` |
| `FormRequest::authorize()` | `#[validate(anyone)]`, `authenticated`, or a custom `authorize` function — **mandatory** |
| `'sometimes'` on PATCH | `Sometimes<T>` |
| password field | `Password` / `PasswordHash` |
| `Route::get('/posts/{post}', ...)` | `src/routes/web.rs` / `src/routes/api.rs`, handlers in `src/http/handlers/`, route model binding preserved |
| `route('posts.show', $post)` / `redirect()->route(...)` | `route!(posts::show, &post)` / `redirect!(posts::show, &post)` (compile-checked) |
| `auth()->user()` | `Authenticated<User>` extractor |
| controller returning JSON | `async fn ... -> laravel::Result<Json<T>>`; `(StatusCode::CREATED, Json(x))` for 201 |
| `implements ShouldQueue` + `$tries`, `$backoff`, `$timeout` | `Queueable` derive + `#[job(...)]` (durations like `2.minutes()`), dependencies via `Inject<T>` |
| `event(new OrderUpdated(...))` + `ShouldBroadcast` | `#[event(broadcast(..))]`, `OrderUpdated { .. }.dispatch().await?`; only `pub` fields are broadcast |
| `routes/channels.php` | `src/routes/channels.rs` |
| `Mailable` | `Mailable` derive |
| Blade | Jinja templates |
| PHPUnit / Pest | `#[laravel::test]` (isolated in-memory app, controllable clock) + `cargo test` |
| long job chains / sagas | consider `#[workflow]` (requires a queue that supports delayed jobs) |

### Common pitfalls to check on every unit

- **Accessors/mutators and appended attributes** (`$appends`, `getXAttribute`): JSON serialization must produce exactly the same keys. Recreate them explicitly (methods or a dedicated response struct).
- **`$hidden`**: a field hidden in PHP must never leak. Use a response struct instead of serializing the model directly when needed.
- **Dates**: serialization format (ISO 8601, timezone, microseconds) identical to Carbon's.
- **Soft deletes, global scopes, observers, model events**: implicit behavior in PHP, must be made explicit.
- **Pagination**: same response shape (`data`, `links`, `meta`) if clients depend on it.
- **Validation error messages and shape** (422 JSON / redirect with errors): compare against PHP.
- **Shared sessions/auth**: if PHP and Rust coexist behind the same domain, check cookie/session compatibility, or isolate by subdomain / API token.

## Phase 4 — Proof of parity (the core of reliability)

Three safety nets, all mandatory:

**A. Ported tests.** Every PHPUnit/Pest test for the unit is rewritten as `#[laravel::test]`. No test is dropped without a justification in the ledger.

**B. Route parity.** Generate the Rust route list and compare it with `.migration/routes.json` (method + URI + auth middleware). Any PHP route missing from Rust must appear in the ledger as "intentionally not migrated".

**C. HTTP parity tests (golden).** On the same seeded database:

```bash
# 1. identical seed for both apps
php artisan migrate:fresh --seed     # then snapshot the database
# 2. start PHP on :8001 and Rust on :8000 against copies of the same snapshot
# 3. replay the same requests and compare
```

Write `.migration/parity.py` which, for each case in `.migration/cases.json` (method, URI, auth headers, body): sends the request to both apps, compares the HTTP status, relevant headers (`Content-Type`, `Location`) and the **normalized** JSON (sorted keys; volatile fields such as auto-increment `id`, `created_at`, CSRF tokens masked via an explicit list), then prints a diff. Cover, for every route: happy path, unauthenticated, unauthorized, invalid input, missing resource (404). For mutations, also compare the database state after the request.

A unit is only "done" when A, B and C are all green.

## The `MIGRATION.md` ledger

Updated after every unit, it is the migration's memory across sessions:

```markdown
## Status
| Unit | Type | Status | Proof | Notes |
|---|---|---|---|---|
| Post | model | ✅ | cargo test models::post (6/6) | $appends excerpt recreated |
| POST /api/posts | route | 🟡 | parity 4/5 | different 422 message |

## Accepted differences
## Blockers (human decision required)
## PHP bugs caught by the compiler
```

At the start of every session: read `MIGRATION.md` and resume at the first unit that is not green.

## Phase 5 — Cutover

1. `cargo build --release` (cold builds are slow, several minutes, and the binary is tens of MB: that's normal).
2. Deploy the binary (your own server or Laravel Cloud), run `migrate` from the binary if needed.
3. Recommended progressive cutover (strangler): route a subset of paths to Rust via the reverse proxy first, monitor errors and latency, then widen.
4. Never recommend a full production cutover while Laravel Rust is in beta without explicitly flagging it to the user.

## Final report to the user

End with: units migrated / total, test results (ported, routes, parity), accepted differences, remaining blockers, and the recommended next step. Never announce "migration complete" if any unit is not green.
