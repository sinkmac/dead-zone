# The Dead Zone

A register of football clubs that no longer exist.

**Working mission line:** The Dead Zone doesn't bring clubs back to life. It remembers
them, every Saturday.

**Status:** project home established. Concept frozen (brief v0.5), schema v0.6 in force,
three spike runs passed (Third Lanark, Lochgelly, Renton). Not yet a build.

---

## What this repo holds

```
docs/
  schema-v0.6-full-partial-blank.md   — the formalised Full/Partial/Blank field states
  [brief]  — see note below; the authoritative brief text is held elsewhere on disk
spikes/
  third-lanark-spike.md    — spike run: rich/abundance case (SFL, 1967)
  lochgelly-spike.md       — spike run: obscure/scarcity case (1928)
  renton-spike.md          — spike run: cross-over (world-champions early history, thin trail)
content/                   — reserved for the register JSON data (not yet populated)
```

All four committed files in `docs/` and `spikes/` are **byte-identical copies**
(sha256-verified) of their source records in the methodology repo. The methodology repo
remains the record of the spike work itself; this repo is the project's forward home.

## On the brief

The frozen brief v0.5 (14 Aug 2026) was given as a chat message, not a disk file. I attempted
to reproduce it as a file here several times and was not confident in a faithful copy (the
reconstruction discipline / R1 applies), so **no hand-typed brief file is committed**. The
authoritative text is the brief in the conversation that started this project, and — where
Sink keeps the working brief — wherever it lives upstream. When a canonical brief file
exists, drop it into `docs/` as `brief-v0.5-frozen.md`.

## Not here (deliberately)

- No permanent project name (working title is a placeholder).
- No page/appearance build, no Echo Map — repo setup only.
- The imagery-tooling gap and the page-appearance copy remain open work, tracked separately.