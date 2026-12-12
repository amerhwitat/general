# VoiceConnect / WorkflowStudio interoperability backlog

## Current boundary

WorkflowStudio's `PeerProtocol::verify` checks peer identity text, sequence equality and the presence of event ID, payload hash and signature fields. It does **not** cryptographically verify the signature. VoiceConnect browser/Electron media and the native C++ VoiceConnect application are separate implementations.

## Sprint 0 — identity and security contract (P0)
- Version canonical peer identity and envelope schemas.
- Use a maintained cryptographic library and verify signatures over canonical bytes, not merely non-empty signature strings.
- Bind keys to explicitly paired peer identities; support key rotation, revocation, replay protection and bounded clock skew.
- Redact credentials and private addressing from logs.

## Sprint 1 — consented node exchange (P1)
- Separate directory discovery from signaling and media transport.
- Require explicit owner consent before persisting endpoints or sharing node metadata.
- Do not scan arbitrary public ranges or harvest open proxies.
- Keep peer presence/reachability as short-lived status, not a durable trust claim.

## Sprint 2 — model metadata exchange (P1)
- Exchange versioned model metadata, capability descriptors, hashes and provenance only after user opt-in.
- Treat executable model weights and prompts as untrusted content; require size limits, hashes, signatures and explicit import approval.
- Keep local learning profiles separate from remote model artifacts; provide export, delete and reset controls.

## Sprint 3 — VoiceConnect interoperability (P0)
- Agree on GUID/key identity, canonical message envelope, signaling authorization and peer consent with `amerhwitat/VoiceConnect-P2P`.
- Keep this protocol separate from media transport. WebRTC/ICE/TURN acceptance belongs to VoiceConnect.
- Add cross-repository compatibility fixtures and negative tests for forged signatures, replay, revoked peers, malformed payloads and oversized model metadata.

## Acceptance

No P2P trust claim until actual signature verification and revocation tests pass. No media connectivity claim until the VoiceConnect clients pass independent-network and TURN-only two-peer tests. No model sharing claim until consent, integrity, provenance and import controls are tested.
