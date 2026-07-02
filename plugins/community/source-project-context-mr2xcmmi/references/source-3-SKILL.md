---
name: gymcore-design-system
description: Generate GymCore design artifacts using the imported GymCore Open Design system.
user-invocable: true
version: 1.1.0
tags: [gymcore, design-system, open-design, brand]
---

# GymCore Design System

Reusable Claude Design / Open Design package for GymCore marketing pages, app prototypes, emails, screenshots, decks, social cards, and support or sales collateral.

## What is inside

- `DESIGN.md` — canonical visual, component, voice, implementation, accessibility, and anti-pattern contract.
- `brand.json` — compact machine-readable token roles and hard brand rules.
- `colors_and_type.css` — drop-in CSS tokens, dark/light theme roles, and primitive app components.
- `variables.css`, `theme.json`, `kit.html`, `kit.dark.html` — compatibility exports and quick light/dark review entry points.
- `assets/` — source-derived Core Mark and lockup SVGs.
- `build/` — runtime favicon, app icon, and tray icon SVGs.
- `fonts/` — local Barlow Condensed, Inter, and JetBrains Mono binaries plus `local-fonts.css`.
- `preview/` — focused review cards for colors, typography, spacing/radius/shadows, components, brand assets, applied surfaces, and source examples.
- `ui_kits/app/` — applied admin dashboard, member profile, AI drawer, and focused component sheet.
- `examples/` — preserved imported HTML artifact, brand spec, critique, brand guide, and brand plan.

## Source context

Generated from Open Design source project `Brand Guide Import` (`b9cf4751-9626-4693-b736-dd9041cc5d9f`) plus the linked local GymCore brand directory. Source evidence establishes the dark product command center, Core Mark, Barlow Condensed / Inter typography, Royal Blue core action, Blue Electric dark-surface accents, Indigo AI fence, and operator-to-operator martial arts vocabulary.

## When to use

Use for any GymCore artifact: product UI, marketing site, demo page, pricing surface, onboarding email, AI drawer, social card, sales deck, support guide, or agent-generated launch asset.

## How to use

1. Read `DESIGN.md` first.
2. Check `brand.json` for compact token roles and non-negotiable rules.
3. Load `colors_and_type.css` in new HTML surfaces; use `variables.css` only for compatibility with tools expecting that filename.
4. Reuse `ui_kits/app/` components before inventing new ones.
5. Check `preview/index.html` and `preview/manifest.json` for reviewable examples.
6. Validate against the minimum checks below before shipping.

## Design-system highlights

- Dark-dominant product UI: `#0A0A0A` page, `#141414` cards, white text.
- Royal Blue `#0032A0` means core product action; Blue Mid `#0047D4` and Blue Electric `#0066FF` form the restrained brand gradient for hero/OG use.
- Blue Electric `#0066FF` is the safe dark-surface accent.
- Indigo `#6366F1` is GymCore AI only.
- Light kit uses `#F5F5F7` / `#FFFFFF` / `#E5E5E7` with Royal Blue actions for email, print, docs, and comparison tables.
- Barlow Condensed uppercase headings; Inter body/UI; JetBrains Mono for code, IDs, and metadata. Local binaries are packaged in `fonts/`; do not reintroduce remote-only font dependencies.
- Controls 6px radius, chips 8px, cards 12px, pricing/feature cards 16px.

## Content contract

Say GymCore, GymCore AI, and getgymcore.com exactly. Use martial arts operations language: belt rank, attendance, rosters, waivers, walk-ins, no-shows, memberships, promotions. Avoid generic fitness SaaS claims and unsupported payment-rate math.

## Minimum checks before shipping

- One H1; no skipped headings.
- Visible labels and focus states for all inputs.
- 44px minimum interactive targets.
- No Royal Blue text on dark surfaces; use Blue Electric for dark-surface text emphasis.
- No Indigo outside AI surfaces.
- Warning badges use black text; errors/success pair color with text, not color alone.
- No fake metrics, emoji feature icons, generic transformation copy, or unsupported payment-rate math.
