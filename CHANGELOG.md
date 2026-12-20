# Changelog

All notable changes to SegWit Paper Wallet are documented here. Versioning follows [SemVer](https://semver.org).

## [1.0.0] — 2026-12-20
Initial public release · เปิดตัวสาธารณะครั้งแรก

SHA-256: `9344cbe29163b9dfa024fa9b9b18bb06ea90eba3c1fe920398f047eea67a8ed7`

### Features
- Single-address **Native SegWit (P2WPKH, `bc1q…`)** paper wallet in one offline HTML file
- Entropy: system CSPRNG, D6, D16, coin, or mouse; optional XOR with the system CSPRNG
- Four-panel fold that seals the private key inside an envelope, with an anti-peek noise panel
- 8 designs, 5 sizes, A4 and Letter, identical backup copies per sheet
- Back page: message and details, repeated address, or public key
- Optional **BIP38** lock on the private key
- **AES-256 encrypted PDF** export with a mandatory password
- 3D folding rehearsal, SPECIMEN test print, pre-print checklist, post-print verification
- Testnet mode for workshops
- 9-item self-test on every load; key generation stays locked if anything fails
