# Sierra Zero Character Manager

Mobile-first, local-first character creation, play reference, and advancement for Sierra Zero.

Live app: https://millcrab.github.io/sierra-zero-character-manager/

## Current milestone — checkpoint 0.11.2

The repository contains the local-first application foundation and the complete approved mechanical data corpus: 24 archetypes, 6 careers, 39 specialization trees, 780 talent nodes, 125 items, and 31 attachments. Character creation includes reversible characteristic, skill, talent, gear, and attachment spending plus motivations and a portrait-ready profile. Play includes Dashboard, Combat, Social, Skills, Gear, and specialization reference screens; Advance includes session updates, specialization trees, skills, and profile editing. Players can export one character, back up the complete roster, and import validated backups including portraits. Remaining work is tracked in `docs/implementation-status.md`; approved rulings are recorded in `docs/ambiguities.md`.

Checkpoint 0.10 adds polished PDF character-sheet export with owned specialization trees, corrected archetype ability formatting, horizontal swipe navigation across Play, Advance, and Manual tabs, and compact combat/social symbol-spend tables using recognizable Genesys glyphs. It also strengthens PWA updates so a newly deployed version replaces the cached application shell automatically instead of leaving an installed phone app on an older checkpoint.

The October 2026 data correction replaces Medicine with Leadership among Counselor's bonus career skills, ensuring its Leadership-based talents have the required skill support.

Checkpoint 0.11 adds complete inventory disposition controls, including chosen sale proceeds and consumable painkillers; a persistent Performance tracker with automatic end-of-session Favor resolution; and a Combat dashboard Critical Injury tracker containing the complete injury table, healing difficulties, and effects.

Checkpoint 0.11.1 makes session XP and Favor-roll inputs genuinely blank and editable, with five-point XP steppers and validated d10 entry; corrects the PDF portrait/header layout; and records persistent archetype ability choices in creation, Summary, Profile, backups, and exported character sheets.

Checkpoint 0.11.2 implements Dedication completely: purchasing or repairing an unassigned Dedication prompts for its characteristic, prevents choosing the same characteristic twice or raising one above 5, applies the permanent increase throughout the app, and records the selection in backups and exported character sheets.

The generated canonical data lives in `src/data/canonical.generated.ts`. Rebuild it from the supplied Sierra Zero PDFs with:

```bash
python3 scripts/import_canonical.py
```

## Commands

```bash
npm install
npm run dev
npm test
npm run build
```

The production build verifies relative GitHub Pages paths, the install manifest, full shell precaching, and the offline fallback. Pushing the repository to a GitHub `main` branch triggers `.github/workflows/deploy-pages.yml`.
