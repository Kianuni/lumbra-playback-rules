# lumbra-playback-rules

Signed JSON playback adapter rule manifests (`ES256` / `P-256` + `SHA-256`).
Clients verify every manifest locally against a pinned public key before activation.

- Stable manifest: `hongguo/stable.json`
- Versioned archive: `hongguo/versions/<sequence>.json`
