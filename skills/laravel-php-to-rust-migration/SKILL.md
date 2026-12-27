---
name: laravel-php-to-rust-migration
description: Migrate a Laravel PHP application to Laravel Rust (beta, Dec 2026) incrementally and verifiably - inventory, scaffold, schema, models, routes, jobs, HTTP parity tests. Use when the user wants to port, migrate, convert or rewrite a Laravel PHP app (or part of it) to Laravel Rust.
---

# Laravel PHP → Laravel Rust migration

Laravel Rust (crate `laravel-rust`, library name `laravel`) is a separate framework, released as a **beta on December 1, 2026**. There is **no official automatic converter**.

> Last verified against **laravel-rust 0.7.0** (December 27, 2026). Pre-1.0 releases ship breaking changes every few days: always trust the installed crate's own docs over this file. This skill makes the migration reliable not by translating line by line, but by enforcing: (1) a single source of truth for syntax, (2) a strict migration order, (3) proof of behavioral parity at every step.

## Non-negotiable rules

1. **Never invent Laravel Rust syntax.** The API is in beta and may change before 1.0. Before writing code for any area (models, validation, queues…), read in this order:
   - `AGENTS.md` and `.agents/skills/*` generated in the Rust project (official skills include `writing-laravel-rust-apps`, `database-and-models`, `validation-and-input`, `auth-and-authorization`, `queues-and-workflows`, `inertia-frontend`, `testing-laravel-rust-apps`, `upgrading-laravel-rust`);
   - **the docs shipped inside the installed crate**: `~/.cargo/registry/src/*/laravel-rust-<version>/docs/*.md` (offline, and guaranteed to match the version you compile against — prefer them to the website). Key pages: `models.md`, `model-relationships.md`, `queries.md`, `schema.md`, `migrations.md`, `validation.md`, `authorization.md`, `routing.md`, `urls.md`, `handlers.md`, `responses.md`, `queues.md`, `workflows.md`, `events.md`, `broadcasting.md`, `mail.md`, `notifications.md`, `templates.md`, `inertia.md`, `testing.md`, `console.md`, `upgrade.md`;
   - the website `https://laravel.com/rust/docs/<page>` only if the crate docs are unavailable;
   - the crate source code as a last resort.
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
| ✅ Native in Laravel Rust | routing, Eloquent-like ORM, validation, queues, mail (Resend/SES), broadcasting/Reverb, Inertia (React/Vue/Svelte), social login, feature flags, OpenTelemetry, localization (≥ 0.5), AI SDK (`ai` feature, ≥ 0.5), API tokens and two-factor authentication (≥ 0.6) | migrate |
| ⚠️ Different | Blade views → **Jinja** templates; FormRequest → `#[laravel::input]` struct; casts/accessors → Rust types; Sanctum tokens / Fortify 2FA → built-in `PersonalAccessToken` / `two_factor` field (≥ 0.6), whose schemas differ from Sanctum's `personal_access_tokens` table and Fortify's `two_factor_*` columns: existing tokens and secrets don't carry over as-is (human decision) | rewrite |
| ⛔ Blocker (no known equivalent yet) | **Livewire, Filament, Nova, Spatie packages**, any PHP-only package | keep in PHP, replace with a Rust crate, or rewrite — **human decision** |

**Stop point:** if blockers exist, present the list to the user with 3 options (partial strangler, rewrite, wait) and wait for their decision. Default recommendation, in line with Laravel's own advice: migrate the hottest parts first (APIs, heavy jobs) and keep the rest in PHP, with both apps sharing the same database.

## Phase 1 — Scaffold

Requirements: Rust ≥ 1.99, Node.js LTS, Git.

```bash
laravel --version        # must start with "Laravel CLI" (otherwise Herd / the old Composer installer shadows the binary: fix PATH, ~/.laravel/bin)
laravel new <app>-rust --rust
cd <app>-rust
```

- Pick the database driver via the Cargo feature in `Cargo.toml` (PostgreSQL by default; SQLite/MySQL via feature) to **match the PHP database**.
- **Pin the framework version** for the whole migration (e.g. `laravel-rust = "=0.7.0"`) and record it at the top of `MIGRATION.md`. Upgrade deliberately (see "Framework upgrades mid-migration"), never as a side effect of `cargo update`.
- Never add `sqlx` as a dependency or import it: since 0.3 the framework has its own driver layer, and all database types live under `laravel::db`.
- Skeletons older than 0.3 shared one Cargo build directory across apps; if you're on one and run several apps, set a per-app `CARGO_BUILD_BUILD_DIR`.
- If the PHP app is multilingual, set `APP_LOCALE` and `APP_FALLBACK_LOCALE` (≥ 0.5) to the `locale` and `fallback_locale` of its `config/app.php`.
- If you reuse the PHP `.env` and it sets `ASSET_URL`: Laravel Rust (≥ 0.7) loads the built Vite assets from that URL at runtime. Set it both where `npm run build` runs and where the app runs, and upload `public/build` to the CDN as `/build` (see `templates.md`), or remove it.
- Read `AGENTS.md` and every `.agents/skills/` file **now**, before Phase 2.
- Initial commit: `git init && git add . && git commit -m "scaffold"`. Commit after each green unit.

## Phase 2 — Database (the foundation for everything else)

Goal: a schema **identical** to the PHP app's, so both apps can share the database.

1. Rewrite migrations in `database/migrations/` with the Rust schema builder (`laravel make:migration <name>` scaffolds one). Recommended for an existing app: **a single baseline migration** reproducing the current schema (from the dump), rather than replaying the PHP history. Rust migrations are **forward-only** (no `down`, no rollback command). Migration functions take `&mut laravel::db::Transaction<'_>` (or `&Connection`); migrations are registered in `src/app.rs` with the module-level `laravel::db::migrations!(fn migrations = "database/migrations");` declaration.
2. Framework tables (queues, cache, feature flags, workflows): `laravel::queue::tables!()`. Make sure they don't collide with Laravel PHP's `jobs`/`cache` tables if the database is shared.
3. If the PHP app uses read replicas: Laravel Rust connections are **sticky by default** (reads go to the writer after a write in the same request/job), whereas Laravel PHP's `sticky` option defaults to off. Align with `DB_STICKY` and record the choice.
4. Lost connections: Laravel Rust (≥ 0.5) reruns a query once on a new connection if the connection drops, writes included (not cursors, not queries inside a transaction). A write the database had already committed can then apply twice: make sure writes that must not repeat (orders, payments) are protected by a unique index, and record any missing one in the ledger.
5. If tables use ULID keys: `laravel::str::Ulid` (≥ 0.4) stores and binds **lowercase**, like PHP's `HasUlids`. Check the existing data for uppercase ULIDs (e.g. written from a raw `Str::ulid()`): on PostgreSQL and SQLite, `find`, route model binding and `where` silently miss those rows. Lowercasing them (keys **and** referencing columns, dropping and re-adding foreign keys around the updates) changes data the PHP app also uses: it's a human decision to record in the ledger.
6. Default table names (and `.constrained()` foreign keys) come from the framework's English plural rules, which may differ from PHP's for irregular or uncountable nouns (they changed in 0.6: `Feedback` → `feedback`, `Medium` → `media`). For every model, compare with the PHP table (`php artisan model:show`) and set `#[model(table = "...")]` whenever they differ; in migrations, use `.references("<table>")` instead of `.constrained()` in that case.
7. IP address columns: `table.ip_address(..)` (≥ 0.6) creates `inet` on PostgreSQL, like PHP's `ipAddress()`. Map them to `std::net::IpAddr`, not `String` (a `String` field can't read `inet`).
8. **Proof:** run `laravel migrate` on an empty database, dump its schema, and diff it against the PHP dump (after normalizing ordering). Only framework tables may differ. Record every discrepancy.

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
| `$casts` enum / json / value object | `#[derive(Enum)]` (text column, serde names), `db::Json`, `db::Embed`; enums carrying data → `db::Json` |
| `where('votes', '>', 1)` (strings) | typed fields `Post::votes`, combinable with `&`, `\|`, `!`; every chain ends with `.await?` |
| lazy loading `$post->user` | **no lazy loading**: explicit `with(...)` required |
| raw `DB::select(...)` | `db::query!` (captures `{var}`, `{...list}` → bound parameters); on PostgreSQL, add explicit casts (`$1::text`) where a string/JSON parameter has no type context, e.g. `concat('%', $1, '%')` |
| `DB::connection()`, `QueryException` | `laravel::db::{connection, default_connection, Connection, Transaction, Row}`; errors via `laravel::db::DatabaseError` or `db::is_unique_violation` / `is_foreign_key_violation` |
| `$fillable` + `Post::create($request->validated())` | `#[laravel::input(fills = Post)]` then `create!(Post { ..input })` |
| `FormRequest::rules()` | fields annotated `#[validate(required, min_length(3), ...)]`; choice rules take an array, even for one value (≥ 0.4): `in:draft,published` → `one_of(["draft", "published"])`, same for `not_one_of`, `contains`, `doesnt_contain`; `required_if:status,a,b` → `required_if(status, ["a", "b"])` (matches any value); `distinct` only on a list (≥ 0.6): `'tags.*' => 'distinct'` → `distinct` on a `Vec<T>`, `'invitees.*.email' => 'distinct'` → `distinct(email)` on the `Vec<Invitee>` |
| `FormRequest::authorize()` | `#[validate(anyone)]`, `authenticated`, or a custom `authorize` function — **mandatory** |
| `'sometimes'` on PATCH | `Sometimes<T>` |
| password field | `Password` / `PasswordHash` |
| `Route::get('/posts/{post}', ...)` | `src/routes/web.rs` / `src/routes/api.rs`, handlers in `src/http/handlers/`, route model binding preserved |
| `route('posts.show', $post)` / `redirect()->route(...)` | `route!(posts::show, &post)` / `redirect!(posts::show, &post)` (compile-checked) |
| `auth()->user()` | `Authenticated<User>` extractor |
| `Auth::attempt()` + `RateLimiter` login throttling | `auth.attempt(..)` throttles by default (≥ 0.6: five attempts per minute per login and client network); match the PHP limit with `.throttle(Limit::per_minute(n))` instead of porting the manual counting |
| controller returning JSON | `async fn ... -> laravel::Result<Json<T>>`; `laravel::http::Created(x)` for 201, `NoContent` for 204 |
| `implements ShouldQueue` + `$tries`, `$backoff`, `$timeout` | `Queueable` derive + `#[job(...)]` (durations like `2.minutes()`), dependencies via `Inject<T>` |
| `ShouldBeUnique` / `$uniqueFor` | `#[job(unique)]` / `#[job(unique_for = 1.hours())]` + `unique_id`; awaiting `queue::dispatch` returns `Option<JobId>` (≥ 0.5), `None` when the duplicate was skipped |
| `event(new OrderUpdated(...))` + `ShouldBroadcast` | `#[event(broadcast(..))]`, `OrderUpdated { .. }.dispatch().await?`; only `pub` fields are broadcast |
| `routes/channels.php` | `src/routes/channels.rs` |
| `Mailable` | `Mailable` derive |
| Blade | Jinja templates |
| `__('Welcome, :name', [...])` / `trans_choice()` | `lang::get!("Welcome, :name", name = ..)` / `lang::choice!(count, singular, plural)` (≥ 0.5); translations live **only** in `lang/<locale>.json`, keyed by the English text: convert PHP array files (`lang/en/*.php`, short keys) and pipe plurals (`{0} ...\|[1,*] ...`) to JSON entries with plural-category objects (`"=0"`, `"one"`, `"other"`); `laravel lang:publish <locale>` adds Laravel's own messages, validation included |
| `Isolatable` command + `isolationLockExpiresAt()` | `#[command("feeds:sync", isolated, isolated_for = 10.minutes())]`, or an `isolated_for` method on a command struct (≥ 0.6; a method still named `isolation_lock_expires_at` is silently ignored and the lock lasts one hour) |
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
- **CSRF failures**: Laravel PHP answers `419 Page Expired`; Laravel Rust (≥ 0.3) answers `403` with the `X-CSRF-Error: token-mismatch` header. Port any frontend or Inertia handler that checks `status === 419` to check that header, and handle `TokenMismatch` in `src/app.rs` error rendering. Record it as an accepted difference.
- **Unknown or wrong-method API routes**: Laravel Rust (≥ 0.3) returns JSON `{"message":"Not Found"}` (404) and `{"message":"Method Not Allowed"}` (405) under the API prefix, and non-`GET`/`HEAD` requests to unknown web URIs get a plain 404. Compare with the PHP responses your clients actually receive.
- **Decimals**: zero values keep their scale (`"0.00"` for `DECIMAL(10,2)`), like Eloquent's `decimal:2` cast; check columns that PHP casts differently. `Decimal::round` (≥ 0.4) rounds halfway values away from zero, like PHP's `round()`.
- **Rate limiting**: Laravel Rust (≥ 0.5) counts guest limits and login throttling per IPv6 `/64` network (IPv4 stays per address). If the PHP limiters key on the raw `$request->ip()`, IPv6 clients sharing a network hit `429` sooner in Rust: record it as an accepted difference, and build custom limit keys from `request.ip_network()`. Throttled logins (≥ 0.6) answer JSON clients with `429`, where a Breeze-style `LoginRequest::ensureIsNotRateLimited()` answers `422`: compare and record it.
- **Resource route parameters**: their names come from the framework's singular rules (`media` → `{medium}`, `data` → `{data}` since 0.6). Check irregular and uncountable resource names against the PHP route list.
- **Upserts on MySQL/MariaDB** (≥ 0.6): a row conflicting on a unique index other than the named columns fails with a unique violation, whereas PHP's `upsert` (`ON DUPLICATE KEY UPDATE`) silently updates that other row. Cover the case in mutation parity tests and record the difference.
- **ULIDs in responses**: `laravel::str::Ulid` (≥ 0.4) serializes in lowercase. A PHP endpoint that exposes an uppercase `Str::ulid()` value will differ; compare the case explicitly, don't mask it.

## Phase 4 — Proof of parity (the core of reliability)

Three safety nets, all mandatory:

**A. Ported tests.** Every PHPUnit/Pest test for the unit is rewritten as `#[laravel::test]`. No test is dropped without a justification in the ledger.

**B. Route parity.** Generate the Rust route list (`laravel route:list`, or `cargo run -- route:list` without the CLI; framework fallbacks such as `/api/{fallback}` are expected) and compare it with `.migration/routes.json` (method + URI + auth middleware). Any PHP route missing from Rust must appear in the ledger as "intentionally not migrated".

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

## Framework upgrades mid-migration

Laravel Rust is pre-1.0 and ships breaking releases often (0.2 through 0.7 all came out in December 2026). When upgrading during a migration:

1. Finish or commit the current unit first; never upgrade with a red unit in progress.
2. Use the project's `upgrading-laravel-rust` agent skill if present. Otherwise bump the pinned version, run `cargo update -p laravel-rust`, and read `docs/upgrade.md` in the new crate source **in full**, applying each version section between the old and new versions in order, oldest first. Each section lists what to search for.
3. Run `cargo fmt`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, `laravel route:list`, then **re-run the full parity suite**, not just the current unit: behavior changes (status codes, serialization, connection handling) can turn previously green units red.
4. Record the upgrade, the version, and any new accepted differences in `MIGRATION.md`.

Moving from 0.3 to 0.4, watch for the changes the compiler won't necessarily flag:

- **ULIDs stored by a Rust app on 0.3 or earlier are uppercase** and no longer match on PostgreSQL and SQLite: lowercase the keys and the columns that reference them in a migration, as described in `docs/upgrade.md`.
- **`required_if(ids, [1, 2])` and other conditional rules** now match any value in the array; to compare the whole array, use `json!([1, 2])`.
- **"Remember me" cookies issued by earlier versions are rejected**: if the Rust app already serves real users, they will have to sign in again when their session expires.

Moving from 0.4 to 0.5, the compiler flags stored `JobId`/`ChainDispatched` values (now `Option`), calls to the removed `retry_on_lost_connection`, and `config::app::App { .. }` literals missing `locale`/`fallback_locale`. It won't flag:

- **Queries are now retried once after a lost connection, writes included**: a committed write can apply twice; add unique indexes where a repeat would be harmful.
- **Guest rate limits and login throttling now group IPv6 addresses by `/64` network**: re-check rate-limit parity cases, and switch custom keys from `request.ip()` to `request.ip_network()` if you want the same behavior.

Moving from 0.5 to 0.6, the compiler flags named `RelationCount` types (now `RelationAggregate<u64>`), full struct literals of `S3Disk`, `Mail`, `Anthropic` and `Cloud` (fill the new fields with `..Type::from_env(env)`) or of AI SDK types missing their new fields, and `#[validate(distinct)]` on a single-value field. It won't flag:

- **Some default table names and resource route parameters changed** (`Feedback` → `feedback`, `Medium` → `media`, `{media}` → `{medium}`), and `.constrained()` follows: pin the old names with `#[model(table = "...")]` / `.references("...")`, then re-run the schema diff and route parity.
- **`isolation_lock_expires_at` is silently ignored**: rename it to `isolated_for`, or the lock falls back to one hour.
- **Login throttling is on by default** (five attempts per minute, JSON `429` instead of `422`): remove manual `rate_limit::attempt` counting and re-check login parity cases.
- **PostgreSQL `ip_address` columns are now `inet`** on freshly migrated databases (tests included): `String` fields fail, switch them to `std::net::IpAddr`.
- **MySQL/MariaDB upserts conflicting on another unique index now fail** instead of updating that row.
- **A user field named `two_factor` is now treated as two-factor credentials** (rename it and keep the column with `#[column("two_factor")]`), and `zh_TW`/`zh_HK` visitors no longer read `lang/zh.json` (add `lang/zh_Hant.json`).

Moving from 0.6 to 0.7, the compiler flags full `config::app::App { .. }` literals missing `asset_url` (add `asset_url: None` or `..App::from_env(env)`). It won't flag:

- **`ASSET_URL` is now honored at runtime** for built Vite assets: if it is set, upload `public/build` to the CDN before deploying, or remove it.
- **`SQS_REGION`, when set, now wins over `AWS_DEFAULT_REGION`** for the `sqs` connection; PHP's default `config/queue.php` reads only `AWS_DEFAULT_REGION`, so check both point to the same queues if the apps share them.
- **Typesense searches filtering on `null` now return an error** (index a boolean field and filter on it instead); Meilisearch errors when a range or list comparison involves `null`.
- **AI SDK**: stored conversations re-read attached files on later turns (keep them), `Attachment::from_url` errors for non-image files on OpenAI-compatible providers, and a `web_search()` domain filter makes Gemini requests fail.
- **`workflow:recover` waits until a run is 15 minutes overdue** before requeuing it.
- **Upgrading doesn't refresh `.agents/skills/`**: ask the coding agent to update them from the matching framework tag (see `docs/upgrade.md`), keeping project-specific changes.

## Phase 5 — Cutover

1. `cargo build --release` (cold builds are slow, several minutes, and the binary is tens of MB: that's normal).
2. Deploy the binary (your own server or Laravel Cloud), run `migrate` from the binary if needed. If the production environment sets `ASSET_URL`, upload `public/build` to the CDN first (≥ 0.7), or pages will request assets the CDN doesn't have.
3. Recommended progressive cutover (strangler): route a subset of paths to Rust via the reverse proxy first, monitor errors and latency, then widen. The Rust server closes idle connections after 75 seconds: keep `SERVER_IDLE_TIMEOUT` above the proxy's upstream idle timeout (or `0`), or the proxy will hit closed connections. Request bodies arriving slower than 16 KB per 60 seconds on average get a `408`: raise `SERVER_BODY_TIMEOUT` (or set it to `0`) if clients upload large files over slow networks.
4. Never recommend a full production cutover while Laravel Rust is in beta without explicitly flagging it to the user.

## Final report to the user

End with: units migrated / total, test results (ported, routes, parity), accepted differences, remaining blockers, and the recommended next step. Never announce "migration complete" if any unit is not green.
