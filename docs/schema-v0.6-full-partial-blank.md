# Dead Zone — Schema: Full / Partial / Blank (Field States) + Visual Treatment

**Date:** 14 August 2026
**Version:** v0.6-schema
**Bases:** brief v0.5 (frozen) "Core object — the club record"; spike records Third Lanark / Lochgelly / Renton (all committed).
**Scope:** Formalises a per-field completeness state on top of the existing per-record Confidence grade. Does NOT touch the brief's Confidence semantics (verified / well documented / partial / sparse / anecdotal), which remain a per-RECORD sourcing grade. Full/Partial/Blank is a per-FIELD content state. The two axes are orthogonal and must not be folded together.

---

## 1. The three field states — defined

Every field carries exactly one of three states. The state is assigned at research time, from the content of the record, under one rule: a field may only be Full or Partial if its content exists and is populated to the standard below. Neither label is earned by weakening the sourcing bar — a field with thin or uncertain sourcing but present content is still graded on its own completeness, and the sourcing exits to Confidence plus the per-field source tier, never to the state.

### EMPTY
Content is absent and cannot be responsibly supplied.
- No sourced quote cleared provenance for Last Voice.
- No record of the club's final XI survives in any reachable archive.
- No chants are documented anywhere.
**Render:** the section renders as a small muted "Not recorded" line (see §3). No prose, no invented content, no padding. The absence IS the content — a club whose archives carry no Last Voice says something about the club.

### FULL
Content is present, complete to the field's own internal standard, and at least one sourced fact supports it. Tier is irrelevant to the state: a tier-3 journalism quote can be Full (its VALUE is graded by per-record Confidence, not the state).
**Examples from the records:** Third Lanark's final XI (all eleven + manager + trainer + scorers); Lochgelly's cause of death (primary + two contributing factors + formal end); the grounds histories.
**Render:** normal editorial weight.

### PARTIAL
Content is present and real, but a defined sub-component is missing / unrecoverable / known to be incomplete.
This is the trap state. Partial MUST meet three tests, in order:
1. **Present** — there is genuinely recovered content (it is not an empty shell).
2. **Gap named, not hidden** — the missing part is a specific, nameable sub-field (a date is unknown, or the record fixes the pattern but not the instance).
3. **Not a sourcer's crutch** — you are not labelling a thin-but-full field as Partial to excuse weak sourcing, and you are not labelling a genuinely-Empty field as Partial to rescue it. Partial is for "we know most of it, but THIS precise part is unknowable," on "we don't have much."

**Canonical live example — the Date-of-Silence dates, Lochgelly:** last SFL league match (24 Apr 1926) and liquidation (Jan 1928) are known; the true final competitive fixture (mid-1927–28 Alliance season) is unknown. The field is Partial: real content, one named gap.

**Render:** §2 (never rendered as Full, never as Blank).

---

## 2. Visual treatment — one-glance disambiguation

The goal: Full reads complete, Blank reads absent, Partial reads "part of it, honestly, and here is where the record ends."

| State | Visual language | Rationale |
|------|-----------------|-----------|
| FULL | Normal weight; the field speaks for itself. | Complete content carries its own authority; no alert needed. |
| EMPTY | Quiet muted "Not recorded" line (tag-set). No fake width, no box pretending, no dressed-up empty slot. The gap is silent, not theatrical. | An absent voice is a fact about the club, but it must look absent, not broken. |
| PARTIAL | The field is rendered carrying a persistent low-ink partial-marker: a small text line under the field of the form "*[field]* continues here; the record runs out [where]." Nothing ornamental, nothing alarming. (Exact wording per field sits in the build-phase artifacts, not this doc.) | The reader must never mistake a Partial for a Full (they would over-trust). The note does that by being read — a caption is read, an alarm is reacted to. |

**Hard no:** Partial is never rendered as dimmed Full (reduced opacity of complete text): that reads as "an older/less-important full" and invites the reader to mentally complete it. Partial is separate content — a held set of known facts plus an explicit, non-fading "this ends here".

**Source guard:** because evidence → state → story, the state is assigned at research time. Partial is assigned when the edited record genuinely runs to an end a source cannot cross; it is not a design-time default. Every Partial field carries its Source trail up to the point of the gap (what was checked, which tiers, what found / what did not), so the gap is itself evidenced, not decorated.

---

## 3. Compression vs visible gaps — DECISION

**Decision: Empty sections render as visible, quiet gaps. The page is not compressed by dropping sections.**

Two of the three spikes (Lochgelly, Renton) returned Empty on Last Voice, chants, final XI, and imagery — the three that most need a home. If a sparse page silently omits those sections, the absence becomes a layout choice, not a fact about the club. The reader cannot tell "this club left no Last Voice" from "I already read that section." Compression hides the very thing the register is about — the documentation gap. So:

- **Full and Partial fields stay expanded** and carry their normal weight.
- **Empty fields render as a named line** — quiet, muted, inseparable.
- **When a page has many empties**, they combine into a single compact "Not recorded" band at the page tail, listing which fields the archive ran out on. This keeps an honest short page without abandoning it to N separate falling separator rows. The band is the absence shown as a list, and it scales to reality (60–70% of a club's fields may legitimately be empty).

Why this over compression:
1. **The register's tone is honesty-first.** A dead-club entry that visually hides its gaps is a weaker memorial. The empty Last Voice is real news about that club.
2. **Re-readability.** A returning visitor should be able to skeleton the dead side at a glance. Compression erases the skeleton.
3. **Cost is near-zero.** An empty band is cheaper to the reader than a place they have to interpolate into nothing. It briefly says "here is what the archive could not give this club."

**One disciplined exception, not a contradiction.** If a field is so thin that even its Part-One-content is shorter than its Empty-marker, judge it down to EMPTY — that is grading, not compression. Never both.

---

## 3b. What this means for the build

The following are deferred to the build phase (page appearance, not schema):
- the exact wording of each field's Empty-band line
- each field's Partial-marker wording
- the research-time state-assignment note for editors

What this document fixes is settled: the three states, their meanings, their renders, and the decision that Empty shows visibly.

---

## 4. Retrofit — the three existing records re-graded

Each field of the three committed spike records was re-graded under the new three-state rule. A field only ever "changed" where the new taxonomy makes an existing labelling explicit. Retrofitting did not require lowering the sourcing bar anywhere, and did not invent Partial content for genuinely Empty fields.

| Field | Third Lanark | Lochgelly | Renton |
|-------|------|------|------|
| identity / dates | **Full** | **Full** | **Full** |
| cause of death | **Full** (primary + 2 contrib + formal) | **Full** (primary + 2 contrib: industrial decline, small gates) | **Full** (primary + 3 contrib + formal) |
| final match | **Full** (date, venue, score) | **Partial** — SFL last known; final-Alliance fixture unknown | **Partial** — scratched to Hamilton Garrison is the end; last played game (Western League) not to be found |
| final XI | **Full** (all eleven + manager) | **Empty** (in the reachable archive) | **Empty** (in the reachable archive) |
| ground then/now + coords | **Full** | **Full** | **Full** |
| then/now imagery | **Empty** (tooling-gap flagged) | **Empty** (tooling-gap) | **Empty** (tooling-gap) |
| Last Voice | **Full** (tier-3, attributed, footnoted) | **Empty** | **Empty** |
| chants | **Full** ("Hi Hi Hi") | **Empty** | **Empty** |
| successor clubs | **Full** (explicit none-as-name-resurrection) | **Full** (successor line + gone) | **Full** (explicit none + junior-caution) |
| status | gone + amateur note | gone | gone |
| confidence (RECORD grade) | well-documented | partial/sparse | well-documented/partial |
| The Lasts block | **Partial** (match/scorers/X present; captain/ticket/away-support absent) | **Partial** (SFL last + record crowd present; final-XI-year / XI absent) | **Partial** (record crowd + last SFL match present; XI / last crowd absent) |

**Net finding: no field needed a label-change to satisfy the new rule.** Every Empty field was already written as Empty, every Full as Full, and the Partial subset (the three The-Lasts blocks) are precisely the present-but-gapped cases the new state handles. No record leaned on Partial as a fig leaf; none invented Partial content for a Blank field.

Note: the three records themselves did not carry a field-level state label before this document — they were written as plain prose with "not documented"/"empty"/"resolved" as natural-language rests. This document is the formal taxonomy those rests were already complying with.

---

## 5. Confidence stays untouched — and why

The brief's **Confidence** (verified / well documented / partial / sparse / anecdotal) is a whole-record signal for "how reliably well do we know this club overall". The new **field-state** is a per-field "this string is real, but ends here". Both must render:
- **Confidence** is the record's ceiling, stated once at the top of the page.
- **Field-state** is the floor, stated per field as rendered.

Full/Partial/Blank changes nothing about the Confidence grade of any of the three records: Third Lanark stays well-documented, Lochgelly partial/sparse, Renton well-documented/partial. The two axes together are the register's honest surface: Confidence says how deep the water is; field-state says where the shore is.

---

## Appendix: the state rule recap (research-time, not render-time)

1. **EMPTY**: content absent and unrecoverable → render quiet, never invent.
2. **FULL**: content present, complete to field standard, one sourced fact.
3. **PARTIAL**: present AND a specific nameable gap AND not a sourcer's crutch.
4. A Partial that was really a thin-but-full source → re-flag to **Full with a low Confidence note**, never stays Partial.
5. States are living: a gap that later resolves re-flaggable up (Partial→Full, Empty→Partial/Full); a thin source dropped later re-flag down. The register is a first-draft truth, not a permanent verdict.
6. Empty is not a licence to lower the sourcing bar; it is a fact on the record that the bar was run as far as it could be and crossed nothing.
7. Do not invent partial content for fields that were genuinely empty. Partial is earned by present content with a named gap, nothing else.

**Next artifacts (for later build):** per-field Empty-band copy; per-field Partial-marker wording; the research-time state-assignment note. Deferred here because these are page-appearance decisions that belong to the build phase, not this schema design.