# Statamic Engineering

Statamic sites, Antlers, Stache, static caching, and addons — for Laravel teams that want editorial speed.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** استاتیک CMS: کالکشن و بلوپرینت، Antlers، Stache، کش استاتیک و افزونه.

## Why this exists

Statamic is a Laravel package with a flat-file content layer (Markdown/YAML) indexed by the **Stache**, a powerful Antlers/Blade template layer, and a polished control panel. It is the fastest way for a Laravel team to ship an editorial site without a database, and it can scale to a database with the Eloquent driver.

## When to use it

- Building a Statamic site, theme, or starter kit.
- Designing collections, blueprints, fieldsets, and Antlers templates.
- Adding an addon (tag, modifier, fieldtype, widget, CP route).
- Multisite, localization, or Persian/RTL.
- Headless/API (REST or GraphQL) on Pro.
- Auditing security, static caching, Stache, or performance.
- Choosing between Statamic, October, Craft, and WordPress.

## What it covers

- Non-negotiables
- Core concepts
- Content modeling
- Antlers and Blade
- Security
- Performance
- Multisite, localization, RTL
- Addons
- Deployment and operations
- Licensing and productization
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Pro license active; renewal date recorded.
- [ ] Collections/blueprints/fieldsets documented; validation in schema.
- [ ] Roles/permissions configured; CP behind 2FA/SSO/VPN.
- [ ] `APP_DEBUG=false`, `APP_KEY` backed up, HTTPS, secure cookies.
- [ ] Static caching tested with protected pages, forms, and logged-in users.
- [ ] Stache warm in deploy; Redis cache in production.
- [ ] Addons reviewed and minimized; API resources scoped.
- [ ] Persian/RTL verified; dates/numbers/search normalized.
- [ ] Backups include content + config + users + assets; restore tested.
- [ ] Queue/scheduler running; search index updated.
- [ ] Handoff docs and license transfer complete.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/statamic-engineering.git ~/.agents/skills/statamic-engineering

# Claude Code
git clone https://github.com/navidamirnejat-design/statamic-engineering.git ~/.claude/skills/statamic-engineering
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/statamic-engineering pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- یک سایت استاتیک با کالکشن و بلوپرینت بساز
- کش استاتیک را برای این سایت تنظیم و ایمن کن
- این افزونه Statamic را از نظر امنیت بررسی کن

Or name it explicitly: *"Use the `statamic-engineering` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`october-cms-engineering`](https://github.com/navidamirnejat-design/october-cms-engineering) — October CMS Engineering
- [`craft-cms-engineering`](https://github.com/navidamirnejat-design/craft-cms-engineering) — Craft CMS Engineering
- [`cms-engineering`](https://github.com/navidamirnejat-design/cms-engineering) — CMS Engineering

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
