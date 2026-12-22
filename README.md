<div align="center">

# 🦀 Laravel PHP → Laravel Rust

**Migrate your Laravel PHP app to Laravel Rust with Claude: incremental, test-verified, no blind rewrites.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Laravel Rust](https://img.shields.io/badge/laravel--rust-0.5.0-orange.svg)](https://crates.io/crates/laravel-rust)
[![Claude Skill](https://img.shields.io/badge/Claude-skill-8A63D2.svg)](#installation)

</div>

---

Laravel Rust shipped on **December 1, 2026**. It's fast, type-safe, and compiles to a single binary. But there's **no official migration tool**, and your app is thousands of lines of PHP.

Asking an AI to "rewrite it in Rust" gives you code that *looks* right and quietly behaves differently: a missing `$hidden` field leaking passwords, a lazy-loaded relationship silently dropped, a date serialized in a different format, a 422 response your frontend can't parse.

**This skill turns Claude into a careful migration engineer.** It migrates one unit at a time and won't call a unit done until tests prove it behaves exactly like the PHP original.

## ✨ What makes it reliable

| | |
|---|---|
| 🔍 **Feasibility check first** | Inventories routes, models, schema and Composer packages, and flags blockers (Livewire, Filament, Nova, Spatie…) *before* any code is written. |
| 📚 **No hallucinated syntax** | Laravel Rust is in beta. Claude must check the project's official `AGENTS.md`, its `.agents/skills/` and the docs before writing code, not guess from memory. |
| 🧱 **Strict migration order** | Schema → models → authorization → validation → routes → jobs → mail → views. Each layer builds on a verified one. |
| 🧪 **Triple verification** | For every unit: ported tests, route-list parity, and **HTTP parity tests** that send identical requests to the PHP and Rust apps and diff the responses. |
| 🛡️ **No cheating the compiler** | No `unwrap()`, `todo!()`, `#[allow]` or `anyone` authorization just to make it compile. Bugs the Rust compiler finds in your PHP code get logged, not hidden. |
| 📒 **Resumable** | Progress lives in a `MIGRATION.md` ledger, so Claude picks up exactly where it left off, session after session. |
| 🚦 **Safe cutover** | Strangler-pattern rollout: route traffic to Rust gradually, with both apps sharing the same database. |

## 🚀 Installation

### Claude Code

```bash
git clone https://github.com/SebastienDerancourt/laravel-rust-skill.git
mkdir -p ~/.claude/skills
cp -r laravel-rust-skill/skills/laravel-php-to-rust-migration ~/.claude/skills/
```

To use it in a single project only, copy the folder into `.claude/skills/` at the project root instead.

### Claude.ai / Claude desktop app

Zip the `skills/laravel-php-to-rust-migration` folder and upload it in **Settings → Capabilities → Skills**.

## 💬 Usage

Open Claude in the folder *containing* your PHP app and ask:

```text
Migrate ./my-app to Laravel Rust using the laravel-php-to-rust-migration skill.
Start with the inventory.
```

Claude will:

1. Produce a `MIGRATION.md` inventory and stop if there are blockers that need your decision
2. Scaffold `my-app-rust/` with `laravel new my-app-rust --rust`
3. Rebuild the schema and **diff it** against your PHP database
4. Migrate unit by unit, each one proven green before moving on
5. Give you a final report: migrated units, test results, accepted differences, remaining blockers

> 💡 **Tip:** start with your hottest API endpoints or heaviest queue jobs. That's where Rust pays off most, and it's the path Laravel itself recommends.

## 📋 Requirements

- Rust ≥ 1.99, Node.js LTS, Git
- laravel-rust **0.5.x** (last verified against 0.5.0; the skill also guides Claude through framework upgrades mid-migration)
- The new [Laravel CLI](https://laravel.com/rust/docs/installation) (`laravel --version` should print `Laravel CLI…`)
- Your existing Laravel PHP app, runnable locally (it serves as the reference for parity tests)

## ⚠️ Honest limitations

- **Laravel Rust is in beta.** APIs may change before 1.0. The skill tells Claude to always check the current docs, but expect some friction.
- **PHP packages don't carry over.** Livewire, Filament, Nova and Spatie packages have no Rust equivalent yet. The skill flags them and asks you how to proceed.
- **This is not a one-click converter.** It's a disciplined process that makes the migration *verifiable*. A large app will still take many sessions.

## 🤝 Contributing

Laravel Rust is moving fast. If you hit a mapping that's wrong or missing (an Eloquent feature, a validation rule, a package equivalent), please open an issue or a PR. Real-world migration reports are especially welcome.

## 📄 License

[MIT](LICENSE)

---

<div align="center">

**If this skill saved you from a silent production bug, consider giving it a ⭐**

</div>
