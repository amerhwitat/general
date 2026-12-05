# VoiceConnect P2P interoperability boundary

This document records the current boundary between WorkflowStudio collaboration and the separate VoiceConnect application.

## Repository findings

- WorkflowStudio has a generic collaboration protocol in collaboration/p2p/PeerProtocol.cpp and PeerProtocol.hpp.
- Its current PeerProtocol::verify checks the expected peer identifier, sequence number and presence of event ID, payload hash and signature text. The implementation explicitly delegates actual cryptographic signature verification to a configured crypto adapter. It is therefore a metadata/replay contract, not a completed cryptographic P2P transport.
- WorkflowStudio's identity/voice document describes explicit pairing, local accounts, OIDC/OAuth2, optional replication and local/remote speech engines. It is not a WebRTC media stack.
- The separate VoiceConnect application lives in [amerhwitat/test](https://github.com/amerhwitat/test/tree/feat/voiceconnect-p2p-camera/voiceconnect-p2p). It provides the Electron/browser WebRTC camera/microphone client, signaling, STUN/TURN configuration, opt-in peer directory and trusted HTTPS directory federation.
- The native C++ desktop lives in [amerhwitat/VoiceConnect-P2P](https://github.com/amerhwitat/VoiceConnect-P2P). Its current UDP voice path does not yet implement ICE/STUN/TURN or DTLS-SRTP; see its WEBRTC_NAT_TRAVERSAL_PARITY.md acceptance plan.

## Interoperability rules

1. Do not treat WorkflowStudio's current PeerProtocol::verify as cryptographic verification.
2. Do not exchange private IP addresses or observed public IPs without a separate, revocable owner consent.
3. Do not perform public IP-range scans or unsolicited port probing for peer discovery.
4. Keep directory discovery separate from live signaling and media routing. A directory result does not imply the peer is currently reachable.
5. Use authenticated signaling and short-lived TURN credentials. Never embed server-side TURN or federation shared secrets in clients.
6. Do not claim P2P voice/video reliability until physical-device tests across independent NAT/firewall environments and forced TURN-relay tests pass.

## Suggested shared identity contract

If these projects later share peer identities, use a versioned GUID-bound identity record, public-key proof of possession, replay-resistant sequence numbers, explicit trust pairing, revocation and canonical serialization. A signature field being non-empty is not proof that a signature is valid. Use a maintained cryptographic library and independent review before relying on the shared identity contract.
