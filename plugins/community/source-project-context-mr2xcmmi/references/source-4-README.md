# GymCore Applied App Kit

Applied interface kit for GymCore product surfaces. It reuses `../../colors_and_type.css` and source-derived components from the imported brand guide.

## Source basis

The kit is grounded in `examples/source-brand-guide.html`, `examples/brand-guide.md`, and `examples/brand-plan.md`: dark product canvas, sticky operator navigation, dense tables, rank/billing/attendance modules, Royal Blue core actions, Blue Electric dark-surface accents, light comparison/email surfaces, and Indigo AI disclosure.

## Structure

- `index.html` — launcher for the applied surfaces.
- `admin-dashboard.html` — sidebar plus operator dashboard with attendance, revenue, rank readiness, no-show, billing, and task modules.
- `member-profile.html` — member profile surface with rank, billing, attendance, notes, and actions.
- `ai-drawer.html` — GymCore AI drawer with disclosure, editable prompt, generated draft, approve/copy actions, and Indigo-only AI styling.
- `components/buttons-and-forms.html` — focused component sheet for actions and labelled fields; use it as the PreviewCard for primitive controls.

## Compatibility entry points

- `../../kit.html` — light kit summary.
- `../../kit.dark.html` — dark kit summary.
- `../../theme.json` — WordPress palette/font export.

## Usage workflow

1. Start from `index.html` to choose the closest surface.
2. Copy the smallest matching component or page section from `admin-dashboard.html`, `member-profile.html`, `ai-drawer.html`, or `components/buttons-and-forms.html`.
3. Keep the CSS dependency on `../../colors_and_type.css` unless the target needs an inline standalone artifact; it loads the packaged local fonts.
4. Maintain real editable controls for prompts, forms, actions, and review steps.
5. Use dark mode for default product command-center screens and light mode for comparison tables, email/print, dense forms, and docs.

## Design notes

Royal Blue is core product action. Blue Electric is the dark-surface text accent. The brand gradient is reserved for hero/OG/featured surfaces, not routine cards. Indigo is GymCore AI only. Warning uses black text. Tables should be dense but readable. Cards use 12px radius and 1px translucent borders. All controls need visible labels, focus states, and 44px minimum targets. Product modules should name real martial arts operations: attendance, rank readiness, no-shows, waivers, memberships, walk-ins, billing, and promotions.

## Component files

- Dashboard modules: metric card, billing queue, rank readiness, no-show tasks.
- Member modules: identity header, timeline table, quick actions, billing state.
- AI modules: disclosure badge, editable prompt, generated draft, approve/copy actions.
- Primitive modules: primary/secondary/AI buttons, badges, labelled inputs, selects, light/dark cards.
