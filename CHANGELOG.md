# Changelog

All notable changes to SegWit Paper Wallet are documented here. Versioning follows [SemVer](https://semver.org).

## [1.1.0] — 2026-12-21
More designs, an orange default, and short BIP38 passwords · ลายเพิ่ม ค่าเริ่มต้นสีส้ม และ BIP38 ใช้รหัสสั้นได้

SHA-256: `58146a5fa32342666e526a614aae8b146fdcef3065a6ebd3c6b4fac643b8a21f`

### Added · เพิ่ม
- **15 new designs**, 23 in total, in three groups with tabs in the picker:
  - **Basic (8):** new **Bitcoin** design in Bitcoin orange `#f7931a`
  - **Festivals (11):** New Year, Children's Day, Chinese New Year, Valentine's Day, Songkran, Bitcoin Pizza Day, Mother's Day, Halloween, Loy Krathong, Father's Day, Christmas
  - **Special occasions (4):** Birthday, Wedding, Graduation, Newborn
- **Password strength meter for BIP38.** It shows how many guesses the password allows and roughly how long an ordinary 8-core computer would need to try them all. The estimate is based on a measured 0.2 s per BIP38 guess per CPU core.
- **ลายใหม่ 15 ลาย** รวมเป็น 23 ลาย แบ่ง 3 หมวด: พื้นฐาน, เทศกาล และโอกาสพิเศษ
- **ตัววัดความแข็งแรงของรหัส BIP38** บอกจำนวนแบบที่ต้องเดา และเวลาที่คอมพิวเตอร์ 8 คอร์ทั่วไปใช้ลองครบ

### Changed · เปลี่ยน
- **The default design is now Bitcoin (orange)** instead of Banknote. · ค่าเริ่มต้นเปลี่ยนจาก Banknote เป็นลาย Bitcoin สีส้ม
- **BIP38 no longer has a 10-character minimum.** Short passwords such as a 4-digit PIN are allowed after the user ticks a risk confirmation. Editing the password clears the tick. · **BIP38 ไม่บังคับ 10 ตัวอักษรแล้ว** ใช้ PIN สั้นได้หลังติ๊กยืนยันความเสี่ยง และแก้รหัสเมื่อไรต้องติ๊กใหม่
- The PDF file password still requires 12 characters. · รหัสไฟล์ PDF ยังบังคับ 12 ตัวอักษรเหมือนเดิม

### Security hardening · เสริมความปลอดภัย
From Gemini review rounds 3 and 5. None of these changed any output; all test vectors still match.
- **PBKDF2 block counter is now a full 32-bit value** (RFC 8018). The old counter was only correct up to 65,535 blocks. BIP38 uses 256, so no key was affected, but larger parameters would have produced wrong results.
- **Wipe now clears the proof values.** With XOR mixing on, the SHA-256 of the rolls and the system random value together give the private key. Both are now zeroed on Wipe and when a new wallet replaces the old one.
- **BIP38 and scrypt now zero their intermediate buffers** (derived key, AES key, XOR-ed key and scrypt work arrays) right after use, including when the password is wrong.
- **ตัวนับบล็อกของ PBKDF2 เป็น 32 bit เต็ม** ตาม RFC 8018 ตัวเดิมถูกต้องถึง 65,535 บล็อก BIP38 ใช้แค่ 256 จึงไม่มีกุญแจใดได้รับผลกระทบ
- **ปุ่มล้างข้อมูลล้างค่าที่ใช้ทวนด้วย** ในโหมดผสม ค่าทั้งสองนี้รวมกันได้ private key จึงต้องล้างทั้งตอนกดล้างและตอนสร้างกุญแจใหม่
- **BIP38 และ scrypt ล้างค่ากลางทิ้งทันทีหลังใช้** รวมถึงกรณีใส่รหัสผิด

### Unchanged · ไม่เปลี่ยน
- Key generation, addresses, WIF, BIP38 encryption format, QR encoder and PDF encryption. Keys and BIP38 keys made with v1.0.0 work the same in v1.1.0.
- การสร้างกุญแจ address, WIF รูปแบบ BIP38 QR และการเข้ารหัส PDF ไม่เปลี่ยน กุญแจที่สร้างจาก v1.0.0 ใช้กับ v1.1.0 ได้เหมือนเดิม

### Verified · ทดสอบ
- 470 printed sheets (A4 + Letter, every design and size) and 230 encrypted PDFs; every QR code decoded correctly
- A key locked with the PIN `1234` decrypts correctly with the independent npm `bip38` library
- 3,000 key derivations still match `@noble/curves` and `@scure/btc-signer`

> ⚠️ Reviewed by an AI (Gemini) only, not by a professional security auditor. · ตรวจโดย AI (Gemini) เท่านั้น ยังไม่ได้ตรวจโดยผู้เชี่ยวชาญด้านความปลอดภัย

## [1.0.0] — 2026-12-20
Initial public release · เปิดตัวสาธารณะครั้งแรก

SHA-256: `7de94f83c812fb8545de939c3e8ee635ea388c27c8af2039da98556d54623e05`

### Features
- Single-address **Native SegWit (P2WPKH, `bc1q…`)** paper wallet in one offline HTML file
- Entropy: system CSPRNG, D6, D16, coin, or mouse; optional XOR with the system CSPRNG
- Four-panel fold that seals the private key inside an envelope, with an anti-peek noise panel
- 8 designs, 5 sizes, A4 and Letter, identical backup copies per sheet
- Back page: message and details, repeated address, or public key
- Optional **BIP38** lock on the private key (minimum 10 characters)
- **AES-256 encrypted PDF** export with a mandatory password
- Eye button on every password field to show or hide what you typed
- 3D folding rehearsal, SPECIMEN test print, pre-print checklist, post-print verification
- Testnet mode for workshops
- 9-item self-test on every load; key generation stays locked if anything fails
