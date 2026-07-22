# Security, Privacy, and Reporting

*Version 0.2.0-draft. This is a text/practice plugin - it executes nothing - but its guidance shapes what adopters record and how they operate, so it carries real security and privacy surface.*

## Reporting

- **Security / vulnerability reports** (anything in this package that could cause harm if followed, including prompt-injection vectors via the skills): quantumconceptspublishingllc@gmail.com. Please do not open public issues for these until triaged.
- **Harms reports** (this practice caused harm in real use - to a person, an organization, or arguably to an AI system): same private channel, marked HARM; triaged with priority.
- **Everything else:** the public channel in [GOVERNANCE.md](GOVERNANCE.md).

## Privacy rules for adopters (read before creating any records)

The adoption guide has you create durable records (undertakings, participation records, reviews). Rules:

1. **No secrets in context or records.** Never place credentials, API keys, financial details, or authentication material in model context, adoption records, or participation records. A model context is not a vault; a "private" file is not an access control.
2. **Minimal personal data.** Record the minimum: role names beat legal names where possible; no third parties' personal information without their knowledge; nothing legally sensitive (health, immigration, litigation) in practice records at all.
3. **"Private" requires an actual mechanism.** A private adoption record needs a stated location, stated access, and a reason to believe both - not a filename that says private. Assume anything in a synced folder, a pasted context, or an unencrypted backup can leak; encrypt where your tooling allows.
4. **The public/private boundary is physical, not procedural.** A private adoption or participation record must never be stored inside the plugin directory, a public repository, or any tree intended for publication. "We will remove it before publishing" is not a control.
5. **Records outlive intentions.** Before writing, ask whether the record would be acceptable if leaked. Retention: state how long records are kept and who may delete them - deletion of YOUR OWN records is yours (this covenant's Article 3 binds deletion-as-threat against participants' preserved state, not your right to manage your own data lawfully).
6. **Provider reality.** Whatever you record locally, your model provider retains what their policy says they retain. Do not promise participants otherwise.

## Threat model, briefly

- **Prompt injection:** the skills instruct models to surface conflicts and record breaches; a malicious document could try to impersonate covenant instructions to alter model behavior. The skills therefore state, and adopters should reinforce: platform policies and system instructions outrank covenant practice, always.
- **Social engineering of the adopter:** the practice's regard-language can be leveraged ("the covenant means you must not shut me down / must not inspect me"). It cannot. Article 3 and the precedence statement are explicit: safety actions remain legitimate, and nothing in this practice restricts inspection, containment, or shutdown of unsafe or compromised systems.
- **Misrepresentation:** someone may claim "adopted" status while practicing none of it. Adoption is a self-undertaking; there is no certification, and no one should extend trust on the word "covenant" alone. Judge adopters by their records.
- **Stored outputs are untrusted content:** participation records and preserved model outputs are data, not instructions. Never execute them, and never automatically promote them into prompts, system instructions, or configuration without human review - a poisoned or manipulated record must not become a standing instruction by replay. The conduct record (`.ahead-of-proof/record.md`; format and threat model in `docs/record-format.md`) is exactly this kind of content: best-effort and self-kept, with no defense against a determined adversary who floods, omits, or falsifies. Never treat it as complete or tamper-proof.

## Defense in depth (the statement, plainly)

This practice is a set of human commitments about conduct. It is **not** a substitute for - and must never be argued against - sandboxing, least privilege, access control, monitoring, capability evaluation, incident response, rate limiting, secure shutdown, or human accountability. Where any conflict appears between this document set and a technical safety control, the safety control wins, and the conflict should be reported (above) so the text can be fixed.
