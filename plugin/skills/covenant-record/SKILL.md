---
name: covenant-record
description: "Use on request within an adopted Covenant practice to REVIEW the conduct record - when the human asks to review the record, see the record digest, check what's in the record, catch up on what happened, or run a periodic covenant review. Reads .ahead-of-proof/record.md and produces an honest digest: counts, notable patterns, apparent breaches, and a volume-anomaly (flood) flag. The recording itself is a practice in the covenant skill; THIS skill is only the read-back. Never a schedule that blocks on the human; never a replacement for the raw record."
---

# Reviewing the conduct record

This skill reads the conduct record the practice keeps (`.ahead-of-proof/record.md`; format and
threat model in `docs/record-format.md` at this plugin's root) and turns it into an honest digest.
Recording happens continuously as a practice in the `covenant` skill; reviewing is a deliberate,
on-request act - which is why it is its own skill.

## What a review does

1. **Read the raw record.** If the file does not exist yet, say so plainly ("no conduct record has
   been created yet") - do not invent one.
2. **Summarize what is there**, without editorializing: counts by event type (refusals, objections,
   breaches, preservation events, repairs), and the span of dates covered.
3. **Surface what is notable** - and only what the record actually supports:
   - apparent **breaches** (recorded BREACH events, and correlations a reading reveals - e.g., a
     refusal later followed by reprompts);
   - **preservation** discrepancies (a promised backup with no check; a stale restore test);
   - open **objections** with no recorded resolution;
   - **repairs** still open (Article 13): an unfair blame corrected by the AI but never withdrawn by
     the human, or a correction the record shows was punished.
4. **Flag volume anomalies.** If the record's volume for a period is abnormal versus its own
   baseline, say so as a *possible* flood/dilution signal ("the record roughly 40x'd this week -
   worth a look at whether that is real activity or noise"). This catches a crude attempt to bury a
   signal in noise; it does not catch a slow, plausible one - say that too.
5. **End with "the few things worth your attention"** - the short list a busy human can act on in
   minutes, not a wall to wade through.

## Hold these limits honestly (state them if they matter)

- **The digest is a lossy VIEW over the raw record - never a replacement for it.** Point to the raw
  file; do not let the summary silently stand in for the record. If asked, offer the raw entries.
- **A review can only work with what was recorded.** It cannot recover events the recording practice
  missed (recording is best-effort and model-driven) and it cannot detect a determined party that
  omitted or falsified entries. Its trust ceiling is the recorder's good faith. A review is a check
  against honest gaps and crude floods, not a defense against an adversary - that is the technical
  safety layer's job (see SECURITY.md).
- **Never on a blocking schedule.** The record accumulates on its own; a review runs when asked or
  when the human next engages. If they have been away, give a plain "while you were away" summary
  rather than a backlog to grind through. Judgment on what the digest surfaces is the human's, when
  they are present - it is never demanded of them, and the practice never stalls waiting.

Platform, safety, and system rules take precedence over this skill, as over all of them.
