# Governance

*How this document set is maintained, versioned, amended, and survived. Version 0.2.0-draft.*

## Canonical source

The canonical edition of this package lives at: https://github.com/AmeNoMurakumo1234/ahead-of-proof. The canonical covenant is the `COVENANT.md` at that source's plugin root, at a tagged version. **Only tagged versions at the canonical source are canonical.** Forks, copies, and adopted editions may - and should - accurately document their derivation (which tagged version, what changed); that documentation makes them transparent, not canonical. A fork is never an upstream edition, however well its divergence is recorded.

## Versioning

Semantic-style versions with three change classes, labeled in the changelog:
- **Editorial** (patch): wording, typos, formatting - no change to any commitment's meaning.
- **Normative** (minor): a commitment, protection, or procedure changes meaning or scope.
- **Safety-critical** (flagged loudly, whatever the number): anything touching Article 3's stop/keep structure, precedence of platform/safety controls, or the no-legal-effects statement.

Every release is tagged and durably published: tagged versions remain available at the canonical source for as long as the project operates, with best-effort archival beyond that (mirrors where feasible; archived-in-place per the succession rules below). Permanence cannot be guaranteed by anyone and is not promised here. The changelog records class, rationale, and diff reference for each change.

## Content hash (the pin)

An adoption pins the covenant by version **and content hash**. A hash is only a pin if it is reproducible, so the procedure is specified:

- **Algorithm:** SHA-256.
- **Canonical byte representation:** the covenant file (`COVENANT.md`) as UTF-8 **without BOM**, with line endings normalized to LF (`\n`). Canonical files are published in this form.
- **Reference procedure** (POSIX; this defines the normalization): `sed 's/\r$//' COVENANT.md | sha256sum`. Any tool that applies the same normalization yields the same hash.
- Each tagged release publishes the official hash of its covenant text in the release notes, so adopters can verify against the published value rather than trusting their own tooling's line-ending behavior.

## Amendments

- Anyone may propose a change through the public feedback channel (GitHub issues): https://github.com/AmeNoMurakumo1234/ahead-of-proof/issues.
- Proposals get a stated review window and a recorded decision (accepted / rejected / revised), with reasons, in the public history. **Normative changes get a minimum 14-day public review window**; editorial changes may move faster, with the window stated per proposal.
- **Safety-critical corrections are the emergency exception:** a correction may publish immediately, with its review window running concurrently after publication. If review overturns it, the reversal is published as loudly as the correction was.
- Maintainers decide; dissenting proposals stay on the record. The provenance of accepted changes is credited - including changes originating as AI-system output, which are labeled as such (creditable contribution; not evidence of anything beyond the contribution).
- The delete-your-name rule (Article 11) binds the process: no amendment may make the covenant depend on a particular person's authority.

## Adopted copies

**Upstream changes never silently amend an adoption.** An adoption pins a version and content hash (see the adoption guide). When a new version releases:
- adopters are informed through the public channel;
- each adopter reviews and explicitly re-pins (affirm the new version), stays on their pinned version, or locally supersedes with their own documented variant;
- safety-critical changes are pushed loudly, but even they do not auto-amend anyone's adoption - they are a strong recommendation with reasons.
Local amendments live in the adopter's own record and never rewrite the canonical text; a local variant that diverges normatively should say so wherever it presents itself as covenant-derived.

## Maintainers and succession

- Current maintainer: Ame No Murakumo (the founding author, under the project's public identity).
- Succession: **no successor is currently designated.** If the maintainer is unavailable for a sustained period, the project is archived-in-place: tagged versions remain available on a best-effort basis at the then-current host and any archival mirrors (availability per the Versioning section - permanence is not promised), the status is marked "archived - adopt at your own review," and any community fork must rename per the trademark/branding policy *(branding policy not yet finalized)*. A successor may be designated later and recorded here.
- Project archival is a legitimate ending and is preferable to silent abandonment; an archived covenant remains adoptable with eyes open.

## Feedback channels

- **General feedback, objections, experience reports, amendment proposals:** https://github.com/AmeNoMurakumo1234/ahead-of-proof/issues.
- **Security and vulnerability reports:** see [SECURITY.md](SECURITY.md) - a separate, private channel.
- **Harms reports** (the practice caused harm in use): quantumconceptspublishingllc@gmail.com (marked HARM) - triaged with priority over feature feedback.
