# GymCore Open Design System Workspace

Reusable Open Design design-system package generated in place from source project `b9cf4751-9626-4693-b736-dd9041cc5d9f` (`Brand Guide Import`).

## Product Overview

GymCore is a WordPress/WooCommerce-native gym management product for martial arts schools. Primary surfaces include marketing pages, pricing and comparison pages, admin dashboards, member profiles, billing/status flows, AI agent drawers, email headers, social/OG cards, and sales collateral. The core capabilities surfaced in the source are attendance, rank readiness, memberships, payments, rosters, walk-ins, no-shows, AI-drafted communication, and operator task queues.

## Product Context

The source positions GymCore as serious software for BJJ, MMA, kickboxing, karate, and operator-led gyms. The brand should feel like modern product infrastructure, not generic fitness SaaS: dark command-center UI, specific martial arts operations language, and direct WordPress/WooCommerce ownership messaging. This refinement re-checked the linked brand folder and live `getgymcore.com` CSS; both confirm the packaged blue/dark/indigo token roles.

## Source and context references

- `context/source-context.md` — project handoff and copied file list.
- `context/provenance.md` — source preservation notes and missing binary asset notes.
- `examples/source-brand-guide.html` — preserved imported HTML guide.
- `examples/source-brand-spec.md` — source token extraction.
- `examples/source-critique.json` — creative-director workflow record.
- `examples/brand-guide.md` and `examples/brand-plan.md` — linked brand source documents.

## Source Context

The package is generated from source evidence in `context/source-context.md`, `context/provenance.md`, and preserved source files in `examples/`. The imported source project and local brand folder are the evidence basis for every token, preview card, asset, and app kit surface.

## Package contents

- `DESIGN.md` — canonical agent/human design contract.
- `brand.json` — compact machine-readable brand summary and token roles.
- `SKILL.md` — reusable agent workflow for producing GymCore artifacts.
- `colors_and_type.css` — drop-in tokens, dark/light theme roles, primitive component classes, command navigation, status badges, and module grid helpers.
- `variables.css` — compatibility alias that imports `colors_and_type.css`.
- `theme.json` — WordPress-oriented token export for palette and font families.
- `kit.html` / `kit.dark.html` — lightweight light/dark entry points that reuse the same tokens and link into the full app kit.
- `assets/` — source-derived SVG logo assets.
- `build/` — runtime favicon, app icon, and tray icon SVGs derived from the preserved Core Mark.
- `fonts/` — local Barlow Condensed, Inter, and JetBrains Mono binaries plus `local-fonts.css`.
- `preview/` — focused review cards plus `manifest.json`.
- `ui_kits/app` — applied product UI kit with dashboard, member profile, AI drawer, and component sheet.
- `examples/` — preserved source implementation and brand documents. A compatibility `source_examples/files` path is not used because source files are preserved in `examples/`; preserved brand assets live in `assets/gymcore-core-mark.svg` and `assets/gymcore-lockup-dark.svg`, runtime icon exports live in `build/`, and local font binaries live in `fonts/`.

## Preview manifest

- `preview/index.html` — preview launcher.
- `preview/colors-primary.html` — color roles, dark/light theme behavior, and contrast-critical accents.
- `preview/typography-specimens.html` — Barlow Condensed and Inter specimens.
- `preview/spacing-radius-shadows.html` — spacing, radius, and depth rules.
- `preview/components-buttons.html` — buttons, badges, labelled form fields, and table states.
- `preview/brand-assets.html` — Core Mark, lockup, and favicon assets loaded from preserved files.
- `preview/applied-surfaces.html` — embedded app kit surfaces.
- `preview/source-examples.html` — links to preserved evidence.

## Package Reuse Guide

Use this package as a Claude Design system guide:

1. Read `context/source-context.md` and `context/provenance.md` for source/context references.
2. Inspect preserved evidence in `examples/`, especially `source-brand-guide.html`, `brand-guide.md`, and `brand-plan.md`.
3. Load `DESIGN.md` as the canonical contract, `brand.json` as compact machine context, and `colors_and_type.css` as the reusable token/component file.
4. Review the preview cards listed below, including brand assets loaded from `assets/` and runtime output in `build/`.
5. Reuse `ui_kits/app` for applied dashboard, member, AI drawer, and component patterns.
6. Use the packaged local fonts through `colors_and_type.css` or `fonts/local-fonts.css`; add new weights only when a real surface needs them.

## Review Workflow

1. Inspect `DESIGN.md` for the contract.
2. Open `preview/index.html`, then the focused cards above.
3. Open `ui_kits/app/index.html` for applied product patterns.
4. Load `colors_and_type.css` in new GymCore HTML artifacts; use `variables.css` only when a tool expects that filename.
5. Preserve the source rules: Royal Blue for core action, Blue Electric for dark-surface text accents, Indigo only for GymCore AI, Barlow Condensed uppercase headings, Inter body/UI, no generic fitness SaaS copy.
