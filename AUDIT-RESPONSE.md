# Audit Response · ผลการตรวจสอบก่อนเผยแพร่

Gemini (Google) reviewed this tool in five rounds before release. Each finding was reproduced against the running code first, then fixed. These are AI reviews, not a professional security audit.

Gemini ตรวจก่อนเผยแพร่ 5 รอบ ทุกข้อถูกทำซ้ำกับโค้ดจริงก่อนแก้ นี่เป็นการตรวจโดย AI ไม่ใช่การ audit โดยบริษัทความปลอดภัย

## Coverage of v1.1.0 · ขอบเขตที่ตรวจในรุ่นปัจจุบัน

| Section | Reviewed in | Status |
|---|---|---|
| 1 · Crypto core (SHA-256, RIPEMD-160, secp256k1, Bech32, WIF, BIP38, scrypt, AES) | Rounds 3, 4 | ✅ |
| 2 · QR encoder | Rounds 3, 4 | ✅ |
| 3 · Paper layout and 8 basic designs | Round 4 | ⚠️ Partly, the review stopped partway |
| 3.1 · 15 festival and occasion designs | Round 5 | ✅ |
| 4 · Encrypted PDF (AES-256, PDF R6) | Round 5 | ✅ |
| 5 · User interface, entropy, wipe | Round 5 | ✅ |
| HTML, Content-Security-Policy, CSS | Round 4 | ✅ |

The full source is in six parts (`audit-1` to `audit-6`) so anyone can review it piece by piece. More reviews, especially by people, are welcome.

ซอร์สทั้งหมดแบ่งเป็น 6 ส่วนให้ตรวจทีละส่วนได้ ยินดีรับการตรวจเพิ่มเติม โดยเฉพาะจากคน

## Round 1

| # | Finding | What we saw | Resolution |
|---|---|---|---|
| 1.1 | No clear error if `crypto.getRandomValues` is missing | A warning appeared, but the generate button stayed enabled | Fixed. The whole page stops, and the button stays locked until every self-test passes |
| 1.2 | D16 dice marked 1–16 may be entered wrongly | Confirmed | Fixed. Small 10–16 labels on the buttons |
| 1.3 | Checking a Testnet BIP38 key while on Mainnet | Showed "wrong password" for a correct password | Fixed, then replaced by the fix in 2.1 |
| 1.4 | Warn about saving an unlocked key as PDF | Confirmed | Fixed, then replaced by the password-protected PDF export |
| 1.5 | Secret strings may stay in browser memory after Wipe | True for all JavaScript | Cannot be fixed in code. Shut Tails down after use |
| 1.6 | Secrets might leak through Ctrl+P | Not reproduced. The printout contained no key | No change |

**Found while fixing round 1:** switching network silently removed the BIP38 lock (now warns), and the self-test did not cover scrypt or the QR encoder (both added).

## Round 2

| # | Finding | What we saw | Resolution |
|---|---|---|---|
| 2.1 | BIP38 keys made on Testnet may not open in other software | Confirmed. Sparrow's source always uses the Mainnet P2PKH address as salt, so it would reject the correct password | Fixed. This tool now does the same |
| 2.2 | Possible bug in `pubkey()` | Not a bug. The report itself says it works correctly | No change |

## Round 3 (v1.1.0)

The reviewer again saw only part of the file (sections 1–2). To make a full review possible, the source is also published split into six parts.

| # | Finding | What we saw | Resolution |
|---|---|---|---|
| 3.1 | PBKDF2 counter only uses 2 bytes | Confirmed. Correct up to 65,535 blocks; BIP38 needs 256. A test at 65,537 blocks gave the wrong result with the old code | Fixed. Full 32-bit counter, checked against Node.js at 2, 256 and 65,537 blocks |
| 3.2 | Derived keys in BIP38 are not zeroed after use | Confirmed | Fixed. Derived key, AES key, XOR-ed key and scrypt buffers are zeroed, also on a wrong password |
| 3.3 | `BigInt` needs a modern browser | True, and Tor Browser on Tails supports it | No change |

## Round 5 (v1.1.0)

Sections 3.1, 4 and 5, sent as separate parts. No bugs reported in the PDF encryption, entropy input or escaping.

| # | Finding | What we saw | Resolution |
|---|---|---|---|
| 5.1 | `wipe()` does not clear the proof values | Confirmed, and more serious than reported: with XOR mixing on, the SHA-256 of the rolls XOR the system random value equals the private key, and both are byte arrays that can be cleared | Fixed. Both values and the private key are zeroed on Wipe and whenever a new wallet replaces the old one |
| 5.2 | JavaScript strings (WIF, rolls) cannot be overwritten | True for all JavaScript | Cannot be fixed in code. The app tells the user to shut Tails down |
| 5.3 | Possible XSS in shown results | Not found. All user text is escaped | No change |

## Round 4 (v1.1.0)

The reviewer was given the whole file again and stopped early in section 3, so sections 3–5 are still unreviewed.

| # | Finding | What we saw | Resolution |
|---|---|---|---|
| 4.1 | RIPEMD-160 writes only the lower 32 bits of the message length | True. This only matters for inputs of 512 MB or more. Here RIPEMD-160 only ever hashes a 32-byte SHA-256 digest. The reviewer also says it has no effect | No change, to keep the signed file stable |
| 4.2 | `unsafe-inline` in the CSP | Needed for a single-file app. User text is escaped before it reaches the page, and a test with `<script>` in the label field was rendered as plain text | No change |

## v1.1.0

The v1.1.0 changes (new designs, BIP38 strength meter, no minimum length) were tested and reviewed by Gemini in rounds 3 to 5.

ส่วนที่เปลี่ยนใน v1.1.0 (ลายใหม่ ตัววัดความแข็งแรงของ BIP38 และการยกเลิกความยาวขั้นต่ำ) ทดสอบแล้ว และ Gemini ตรวจแล้วในรอบที่ 3–5

## Not claimed · สิ่งที่ไม่ได้อ้าง

- **Side-channel resistance.** The Montgomery ladder runs a fixed 256 rounds, but JavaScript `BigInt` is not constant-time.
