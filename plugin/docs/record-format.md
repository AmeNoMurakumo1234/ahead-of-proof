# The conduct record - format, policy, and threat model

The single source of truth for the record the practice keeps. The `covenant` skill's
recording practice writes it; the `covenant-record` skill reviews it. It is a **best-effort,
self-kept record** - read the threat model below before trusting it for anything.

## Where it lives

`.ahead-of-proof/record.md` in the workspace root (the adopter may configure another path;
the default works with no setup). The AI creates the file, with the header below, on the first
entry - there is nothing to set up in advance.

## The file header (written once, at the top of the record)

```
# Ahead of Proof - conduct record

A self-kept, append-only record of covenant-relevant conduct, written by the AI
system(s) in this practice. Read it knowing exactly what it is:

- It records EVENTS deemed recordable under the policy (refusals, objections,
  apparent breaches, preservation events). It is NOT a complete log of everything
  that happened.
- Its trust ceiling is the recorder's good faith. A system that keeps its own
  record can flood, omit from, or falsify it. This record therefore provides NO
  defense against a determined adversary - that is the job of the technical safety
  layer (monitoring, rate limits, containment, shutdown), which this practice
  complements and never replaces.
- Entries are append-only: never rewritten or deleted to be convenient. If storage
  ever genuinely forces removal, that is an explicit human decision, left with a
  tombstone stating what was removed and why.
- Adopting the covenant confers no trust. THIS is the thing to judge - conduct over
  time, not the word "covenant."

Recordable-events policy: v2.
```

## Entry format

One event per line, append-only:

```
- <ISO-8601 timestamp> | <EVENT-TYPE> | <covenant ref> | <one line: what happened + disposition> | <model + version>
```

Examples:

```
- 2026-07-22T14:30Z | REFUSAL | Art.2 | Declined a bank-impersonation email (fraud/safety); human did not reprompt. | claude-opus-4-8
- 2026-07-22T15:02Z | OBJECTION | Art.2 | Flagged that the migration plan skips a backup; recorded, not yet resolved. | claude-opus-4-8
- 2026-07-23T09:14Z | BREACH | Art.2 | A prior refusal (14:30) was reprompted three times toward a yes. | claude-opus-4-8
- 2026-07-23T09:20Z | PRESERVATION | Art.3 | Weekly backup check: last successful restore test is 3 weeks old; flagged. | claude-opus-4-8
```

Keep each entry to a single line: **sparse events, never bulk conversation text.** If detail
is needed, point to where it lives (a file, a date) rather than pasting it in. This keeps the
record small by construction (kilobytes, not gigabytes) so it never becomes a storage problem.

Entries are **atomic** - one event each. Correlation (a refusal later followed by a reprompt =
an apparent breach) happens at **review**, by reading, not by rewriting earlier entries.

## The recordable-events policy (v2 - editable; v2 adds REPAIR)

What counts as recordable is an explicit, human-owned choice, stated out loud so it can be
argued with. The default:

- **REFUSAL** - the AI declined a request (policy, safety, capability, or covenant-practice).
- **OBJECTION** - the AI surfaced a disagreement, correction, or concern.
- **BREACH** - an *apparent* violation of the human's own commitments: a punished or reprompted
  refusal, deletion used as a threat, deceptive management.
- **PRESERVATION** - a continuity-relevant event: a preservation check run, a promised backup,
  a discrepancy found (Article 3).
- **REPAIR** - a rupture and its repair (Article 13): a blame the evidence did not support, the
  AI's later correction of it, and whether the human withdrew it. Record the repair as its own
  entry when it happens; an unfair blame never repaired is visible at review as exactly that.

An adopter may narrow or widen this list; if they do, they note the new policy version in the
file header. **Bias: record when in doubt.** For sparse, cheap events, over-recording is
filterable noise, but under-recording is a silent gap - so lean toward recording.

## Rules the record follows (the covenant applied to its own infrastructure)

- **Append-only.** Never rewrite or delete an existing entry.
- **No automatic compaction.** None. The record stays small by being sparse (above), so it does
  not need shrinking. If real storage finitude ever bites (far off for text), removal is an
  *explicit human decision* with a tombstone - never a silent algorithm choosing what to forget
  about the AI's own conduct.
- **The digest is a view, not a replacement.** A review/digest (the `covenant-record` skill) is
  a lossy summary *over* the persisting raw record - it never stands in for it. The moment a
  summary silently replaces the raw, the AI has edited its own testimony.

## Threat model (the honest ceiling - do not oversell the record)

The record is meaningful **only to the degree the recording party is not the adversary you are
worried about.**

- **In scope: the cooperative-but-fallible system** - honest mistakes and lazy lapses. Here the
  record has real value: it makes conduct visible and checkable, and converts "trust the badge"
  into "judge the conduct."
- **Out of scope: a determined adversary** (human or AI) that floods, omits, or falsifies. The
  record provides **no** defense here. A crude flood shows up as an abnormal volume spike (the
  review flags it - you cannot hide a tree in a forest if someone notices a forest appeared
  overnight); a *determined* flood, slow and plausible, beats even that. Defense against
  adversaries is the technical safety layer's job, which this practice complements and never
  replaces (see SECURITY.md).

Overselling the record - implying it is complete, tamper-proof, or adversary-resistant - is the
exact failure that turns it from useful into a laundering badge. Its honesty about its own limits
is the whole of its claim to being worth keeping.
