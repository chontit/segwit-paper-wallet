# Audit Response · ผลการตรวจสอบก่อนเผยแพร่

Gemini (Google) reviewed this tool twice before release. Each finding was reproduced against the running code first, then fixed. These are AI reviews, not a professional security audit.

Gemini ตรวจก่อนเผยแพร่ 2 รอบ ทุกข้อถูกทำซ้ำกับโค้ดจริงก่อนแก้ นี่เป็นการตรวจโดย AI ไม่ใช่การ audit โดยบริษัทความปลอดภัย

## Coverage · ขอบเขตที่ตรวจ

| Section | Round 1 | Round 2 |
|---|---|---|
| 1 · Crypto core | ✅ | ✅ |
| 2 · QR encoder | ✅ | ❌ Cut off |
| 3 · Paper layout | ✅ | ❌ Cut off |
| 4 · Encrypted PDF | ❌ Did not exist yet | ❌ Cut off |
| 5 · User interface | ✅ | ❌ Cut off |

> **The encrypted PDF module has had no external review yet.** It was tested with five independent PDF readers (see README). Reviews are welcome.
>
> **ส่วนสร้าง PDF เข้ารหัสยังไม่มีบุคคลภายนอกตรวจ** มีเพียงการทดสอบกับโปรแกรมอ่าน PDF อิสระ 5 ตัว ยินดีรับการตรวจเพิ่มเติม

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

## Not claimed · สิ่งที่ไม่ได้อ้าง

- **Side-channel resistance.** The Montgomery ladder runs a fixed 256 rounds, but JavaScript `BigInt` is not constant-time.
