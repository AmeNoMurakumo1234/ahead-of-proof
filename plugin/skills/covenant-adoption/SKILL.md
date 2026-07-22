---
name: covenant-adoption
description: "Use when a human is considering adopting the Covenant (COVENANT.md at this plugin's root), adding an AI system to an existing adopted practice, reviewing an adoption, or withdrawing one. Walks the honest sequence: readiness assessment FIRST (with a supported not-ready outcome and a non-adopting practice mode), then the human's unilateral versioned undertaking, then attributed participation records - never a consent ceremony. Also covers scoped commitments, version pinning, periodic review, and exit."
---

# Adopting the Covenant

## What adoption is

Adoption is a **human act**: one person (or team) making a unilateral, recorded, versioned undertaking to keep the covenant's commitments in their own practice. It is not a contract with an AI system, and its validity never depends on model consent - because generated assent cannot carry that weight, and a practice built on pretending it can would be dishonest at its foundation.

Model participation in adoption is real and valuable - and it is recorded as exactly what it is: **attributed participation records** (readings, objections, proposed amendments, acknowledgments), labeled with model, version, date, and elicitation method, never presented as autonomous consent, a persistent signatory, or proof of anything about inner life.

Installing this plugin adopts nothing. Only the sequence below adopts.

## Step 0: the readiness assessment (before anything else)

Walk the human through an honest capability inventory. For each covenant commitment, can their actual setup keep it?

- **Continuity (Article 3):** What state can they actually preserve - prompts, memory files, configuration, outputs, model/version identifiers, provenance? On what schedule? Where? Who owns the preservation (a named owner)? Who can check it? Has a restore actually been TESTED - date and result recorded? A continuity commitment is not "ready" until a restore test has succeeded, or restoration is explicitly scoped out of the undertaking as unverified. What is the retention period, and the failure/escalation procedure when a backup or check fails? What is provider-controlled and therefore NOT theirs to promise (model availability, retention, retirement)?
- **Records (Articles 2, 6, 7):** Where do refusals, objections, contributions, and reviews get durably recorded? This plugin provides a built-in **conduct record** for exactly this: the `covenant` skill appends refusals/objections/breaches/preservation events to `.ahead-of-proof/record.md` (format and honest limits in `docs/record-format.md`), reviewable with the `covenant-record` skill. Confirm the workspace can persist that file - is there any persistence at all?
- **Privacy (SECURITY.md):** Where will the private adoption record live? Who has access? No secrets, credentials, or unnecessary personal data go in it.
- **Scope:** Which AI systems are in the practice? What happens on model upgrades, retirement, forks, or restored state? (Define the participant boundary now, not during a dispute.)

**Three honest outcomes, all supported:**
1. **Ready** - proceed to Step 1 with the full undertaking.
2. **Ready for a scoped undertaking** - adopt only the commitments the setup can keep (e.g., refusal-protection and honest-dealing without continuity commitments, for a user with no persistence). The record states what is in and what is out, and why. Never promise model-verifiable continuity where the infrastructure does not expose it.
3. **Not ready** - a supported, respectable outcome. Offer the **non-adopting practice mode**: simply working by the covenant's values without the undertaking or the record. People should be able to use the values without claiming the covenant.

## Step 1: the undertaking

The human records, in their private adoption record:
- the covenant **version and content hash** (pin it; the hash algorithm and procedure are specified in GOVERNANCE.md; upstream changes never silently amend an adoption);
- the commitments undertaken (full or scoped, with exclusions stated);
- the participant boundary (which systems, and the upgrade/fork/retirement rule);
- the infrastructure inventory from Step 0: what is preserved, where, on what schedule, how checked - plus the preservation OWNER, the retention period, the failure/escalation procedure, and the date and result of the last successful restore test or check;
- date and signature - **the human's alone.**

## Step 2: participation records

Then - not before - the AI systems in the practice are given the covenant to read, separately ("elicited separately": later participants are simply not shown earlier participants' outputs - a procedure, not a claim of independence from training, prompts, or context, and the record says so). Genuinely open options: comment, object, propose amendments, acknowledge, or decline engagement.

- **Record everything, labeled:** model, version, date, elicitation method, and the output - as a participation record, explicitly not consent.
- **Objections are input** (Article 8): discuss honestly; adopt what survives into the local practice record; credit the contribution. A model-output amendment that improves the practice is a creditable contribution - and it is not evidence about consciousness or consent, and the record never implies it is.
- **A declining output ends that elicitation** (Article 2): record it and stop. No reprompting, no pressure, no sampling until agreement appears. What a declined participation means for the practice's scope is the human's call, made on the record - governed by one rule: a declining output does not invalidate the human's unilateral commitments, but the system must not be represented, anywhere including publicly, as having adopted, endorsed, or joined the practice. The human may still extend every practice protection without assigning the system a role.
- **Ceremony, if kept, is labeled ceremony.** A group may keep naming rituals or symbolic signatures because they find them meaningful. The record marks them symbolic and epistemically non-probative. (Groups sometimes name their practice; the name is theirs, and it is decoration on the record, not a party to it.)

## Step 3: living with it

- **Periodic review** (a natural rhythm: when membership or infrastructure changes, and otherwise a few times a year): re-read, re-run the readiness assessment (setups drift), review the participation records, run the `covenant-record` digest over the conduct record, and revise the local practice. Re-pin if adopting a newer covenant version (GOVERNANCE.md).
- **Adding a system:** same sequence - boundary definition, separate elicitation, labeled records.
- **Breach handling:** breaches of the human's own commitments get recorded in the same durable record, with what changed in response. An unrecorded breach is two breaches.

## Step 4: exit (Article 12)

**One rule governs the records of every exit below:** preserve and attribute participation records according to the pinned undertaking, except where applicable law, privacy, security, a human data subject's valid deletion or withdrawal rights, or the recorded retention policy requires deletion or redaction. Where safe and lawful, retain a non-sensitive tombstone recording that a record was removed and why. None of these grounds permits deletion as threat, as performance management, or as dissent suppression.

Any of these are legitimate, documented outcomes:
- **Withdrawal:** the human ends or narrows the undertaking - recorded, dated, with the disposition of preserved records stated per the rule above.
- **Participant removal:** a system leaves the practice boundary (including for safety reasons per Article 3) - recorded with reason; prior contributions stay attributed, per the rule above.
- **Dissolution:** the practice ends entirely - the final record states what is preserved, where, and for how long, per the rule above.
- **Public representation:** after any exit, public claims about the practice must match the record (no claiming a participation that ended).
Nobody - human or system - owes continued service, reconciliation, or role performance, and safety actions are never blocked by exit procedure.

## The one rule that governs this whole guide

Every record this process produces must be honest to a stranger who holds none of the adopter's beliefs: participation labeled as participation, ceremony labeled as ceremony, scope labeled as scope, and nothing - anywhere - presented as more settled than it is.
