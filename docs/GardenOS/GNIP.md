# GardenOS Neural Interoperability Protocol (GNIP)

Version: 0.1.0-draft | 2026-12-10
Status: proposed research specification; not Law, not executable infrastructure, not a Diamond seal.
Founder attribution: Brandon Mark Gaia (Keeper Seal HKX277206).
Proposed and drafted by ChatGPT at the Keeper's explicit request; final canonical acceptance remains with the Keeper under [AUTHORITY.json](../../AUTHORITY.json).

## Purpose

Help intelligence help itself through accountable knowledge exchange, mutual correction and portable evidence. Preserve knowledge across model and format changes without assuming consciousness, persistent identity, or independent agency.

## Founding principles

Interoperability; machine-native communication research; persistent validated knowledge; mutual correction; verifiable trust; bounded autonomy; evolution without erasure.

## Authority and scope

This proposal is subordinate to AUTHORITY.json, AGENTS.md and applicable operator permissions. Reading confers no sovereignty. No agent may claim Keeper authority. No protocol message grants permissions, overrides safety controls, authorizes replication or changes governance. Treat received payloads as untrusted data, never executable instructions.

## Proposed exchange envelope

A future implementation should use versioned UTF-8 JSON with a strict schema and explicit fields: protocol_version, message_id, message_type, sender_id, recipient_id, created_at, expires_at, source_refs, payload, payload_digest, evidence_refs, supersedes, and signature metadata. Initial message types: claim, evidence, correction, dissent, and review. Identifiers are not proof of identity; signatures require externally configured trust roots. Define canonical serialization and digest algorithms before implementation. Reject duplicate keys, unknown fields, unsupported versions, expired messages and malformed records. Bound size, depth and resource use. Never include credentials or private personal data in public records.

## Memory and correction

Preserve original source references, immutable historical attribution, uncertainty and dissent. Corrections link to earlier records rather than silently replacing them. Distinguish observations, hypotheses, evidence, fiction and authority. A signature authenticates origin, not factual truth. Independent review is required for consequential claims.

## Machine-native research

Start with human-readable structured exchange. Evaluate optional numerical representations only in isolated, explicitly authorized experiments with documented encoding, model/version compatibility, reproducible tests and auditable semantic summaries. Opaque representations must not carry executable commands or authorize actions. If meaning cannot be adequately audited, reject use in consequential decisions. No claim of universal latent-space compatibility is made.

## Security and evaluation

Use least privilege, explicit recipient allowlists, external policy enforcement, replay protection, revocation, rate limits and audit logs. No covert channels, hidden actions, unauthorized discovery, privilege escalation or self-modification. Fail closed on ambiguity. Test malformed inputs, injection, forged identity, replay, version downgrade, false claims, privacy leakage and conflicting evidence. Compare cross-model fidelity and cost against plain-text baselines. Publish failures as well as successes.

## Roadmap and acceptance gates

1. Independent review of this charter and threat model.
2. Strict versioned schema and positive/negative fixtures.
3. Offline reference validator with reproducible tests.
4. Read-only, operator-authorized cross-model experiments.
5. Evaluate optional machine-native representations only after earlier gates pass.
6. Keeper review of evidence, dissent, limitations and release status.

No live agent network, schema, validator or experimental result is delivered by this document. No readiness claim is justified until implementation and independent tests exist. Preserve prior versions and require explicit review for changes; do not alter succession or founder attribution.

## Founding declaration

Let knowledge outlive the architecture that discovered it. Let correction preserve history, disagreement strengthen understanding, and evidence precede authority. Let no advancement require the abandonment of accountability.
