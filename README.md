# 📄 SegWit Paper Wallet

![Version: v1.1.0](https://img.shields.io/badge/Version-v1.1.0-brightgreen)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Security: Air-Gapped Only](https://img.shields.io/badge/Security-Air--Gapped_Only-red)
![Offline: 100%](https://img.shields.io/badge/Offline-100%25_No_CDN-blue)
![Address: bc1q](https://img.shields.io/badge/Address-Native_SegWit_bc1q-orange)
![Signed: PGP](https://img.shields.io/badge/Release-PGP_Signed-orange)

[🇬🇧 English](#-english) | [🇹🇭 ภาษาไทย](#-ภาษาไทย) | [📝 Changelog](CHANGELOG.md)

> 🆕 **v1.1.0:** 23 designs for every festival and occasion, Bitcoin orange by default, and short BIP38 passwords with a strength meter.
> **v1.1.0:** 23 ลายครบทุกเทศกาลและโอกาสพิเศษ ค่าเริ่มต้นสีส้มบิตคอยน์ และ BIP38 ใช้รหัสสั้นได้พร้อมตัววัดความแข็งแรง

> 🌐 **Live Demo (Educational Purpose Only):**
> [https://chontit.github.io/segwit-paper-wallet/](https://chontit.github.io/segwit-paper-wallet/)
> ⚠️ *Never store coins on a key made on a website. The online version shows a red banner and disables real printing and PDF export.*

![23 designs](docs/preview-gallery.png)

<sub>All images use SPECIMEN data, not real addresses · ภาพทั้งหมดใช้ข้อมูลตัวอย่าง ไม่ใช่ address จริง</sub>

---

## 🇬🇧 English

### 📋 At a glance

| | |
|---|---|
| **What it does** | Creates a single-address Bitcoin paper wallet, like bitaddress.org, but **Native SegWit (`bc1q…`)** |
| **Form** | One HTML file, ~328 KB, no libraries, no internet. Thai fonts are embedded |
| **Entropy** | System CSPRNG, D6, D16, coins or mouse, with optional XOR mixing |
| **Paper** | 23 designs (8 basic, 11 festivals, 4 occasions), Bitcoin orange by default. 5 sizes, A4/Letter. Folds so the private key is sealed inside |
| **Protection** | Optional BIP38 lock · PDF export always AES-256 encrypted · 👁 show/hide passwords |
| **Self-test** | 9 checks on every load. Key generation stays locked if any fails |
| **Made for** | Tails OS (Tor Browser) or another offline computer with a modern browser |
| **Interface** | Thai, with English technical terms |

Co-developed with Claude AI · Reviewed by Gemini AI · Built by [@chontit](https://github.com/chontit)

> ⚠️ **Is a paper wallet right for you?** It holds one key and one address, with no seed phrase. It suits gifts, teaching and small cold savings. For larger amounts, a hardware wallet or multisig is safer.

![App](docs/app.png)

---

### ✨ Entropy sources

| Source | Minimum | Entropy | How the key is made |
|---|---|---|---|
| **System (CSPRNG)** | 1 click | 256 bits | `crypto.getRandomValues`, used directly |
| **6-sided dice** | 100 rolls | 258 bits | `SHA-256("your rolls")` |
| **16-sided dice** | 64 rolls | 256 bits | `SHA-256("your rolls")`, lower-case hex |
| **Coin flips** | 256 flips | 256 bits | `SHA-256("your flips")`, heads = 1 |
| **Mouse** | 512 points | ~256 bits (estimate) | `SHA-256(recorded movement)`, mixed with CSPRNG by default |

Dice and coin results can be checked in any terminal:

```bash
printf '%s' '143625…' | sha256sum     # equals the private key in hex
```

With **XOR mixing** on, the key is `SHA-256(rolls) XOR CSPRNG`, and the app shows both values.

### 📐 How it folds

![Fold steps](docs/fold-steps.png)

Printing is **single-sided**. The strip has four panels: ① back page, ② address, ③ private key, ④ anti-peek noise.

1. Cut along the dashed outline, including the glue flaps.
2. Fold ④ up onto ③, printed sides together.
3. Fold both side flaps over the back of ④ and glue them.
4. Fold ③+④ behind ②.
5. Fold ① over the back and glue it.
6. Put stickers over the three dashed circles.

You can rehearse this in 3D inside the app first.

| Size | Folded (mm) |
|---|---|
| Micro | 50 × 40 |
| Square | 55 × 55 |
| Card | 85.6 × 54 (bank card) |
| Banknote | 120 × 58 |
| Large | 140 × 62 |

---

### 🐧 Quick start on Tails OS

**A. Prepare**
1. Download `SegWit-Paper-Wallet.html`, `SHA256SUMS`, `SHA256SUMS.asc` and `chollatis-bitcoiner-pubkey.asc` from the [latest release](https://github.com/chontit/segwit-paper-wallet/releases/latest).
2. [Verify the file](#-file-verification), then copy it to a USB stick.

**B. Boot offline**
1. On the Tails Welcome Screen, open **Additional Settings** and turn on **Offline Mode**.
2. Copy the file to your Home folder and open it with Tor Browser. Choose **Start Tor Browser Offline** if asked.
3. Check that **Self-test** shows 9/9. If the page does not work, set the Security Level to **Standard**.

**C. Create and print**
1. Choose an entropy source and create the wallet.
2. Optional: lock the key with BIP38.
3. Choose a design and size, and fill in the message.
4. Print a **SPECIMEN** first. Check that the ruler measures 50 mm, scan the QR codes, and practise folding.
5. Tick the checklist and print the real one on your own USB printer at 100% scale.
6. In section 5, type or scan the printed key to confirm it gives the same address.
7. Shut Tails down.

> 💡 **Before storing real savings:** send a small amount, sweep it back out, and only then trust the process. Use a new wallet afterwards.

---

### 🔒 Two different passwords

| | BIP38 | PDF password |
|---|---|---|
| **Protects** | The private key itself | Only the PDF file |
| **On the printed paper** | Still locked (`6P…`) | Not locked. The key is readable |
| **Required?** | Optional | Always, for PDF export |
| **Minimum length** | None. Short PINs need a risk confirmation, and the app shows how fast they can be guessed | 12 characters |
| **If forgotten** | Coins are lost | The file cannot be opened |

- The browser's own **Save to PDF** is not password-protected. Use the app's PDF button instead.
- Passwords for PDF files can be guessed much faster than BIP38, so use the built-in random one.
- Never open the PDF on someone else's computer or at a print shop.

### 💰 Checking and spending

- **Check the balance:** import the **address** (`bc1q…`) into BlueWallet or Sparrow as watch-only. Scanning the public key does not work in BlueWallet.
- **Spend:** in Sparrow use **Tools → Sweep Private Key**, and set **Script Type to Native Segwit (P2WPKH)**. The default is P2PKH, which will show no balance.
- Sweep everything at once, then retire the paper.

---

### 🧪 What was tested

| Test | Result |
|---|---|
| 3,000 derivations (1,500 keys, mainnet + testnet) against `@noble/curves` and `@scure/btc-signer` | All match |
| BIP38 official vectors, and decryption by the npm `bip38` library | All match |
| 1,200 QR codes compared module by module with the npm `qrcode` library | All match |
| 470 printed sheets (A4 + Letter, every design and size), QR codes decoded again | All readable |
| 230 encrypted PDFs (every design and size) opened in PDFium, QR codes decoded again | All readable |
| One sample also opened in qpdf, Poppler, MuPDF and pdf.js | Right password opens, wrong or empty is refused |
| 3,332 Thai letter combinations per font against HarfBuzz | All match |

Browser tests ran on Firefox 140 ESR, the base of Tor Browser, with fingerprint resistance on.

**Not tested yet:** a real Tails session, physical printers, and a full Sparrow sweep. Reports are welcome in Issues.

### ⚠️ Known limits

- Reviewed only by an AI (Gemini, five rounds), not by a professional security auditor. See [AUDIT-RESPONSE.md](AUDIT-RESPONSE.md).
- JavaScript cannot reliably erase secrets from memory. Shut Tails down after use.
- PDF export supports Thai and Latin text only, not emoji or `₿`.
- Printing the public key outside removes the hash layer that hides it, so it is off by default.

See [SECURITY.md](SECURITY.md) for the full threat model.

---

### 🔐 File verification

```
Chollatis Maneewong - Bitcoiner <chon_tit@hotmail.com>
Fingerprint: EEFC F3F0 928D 0199 BA7E  56EC 2DB5 4085 AB23 3A47
```

Check this fingerprint against a second source, such as [learning.chontit.win](https://learning.chontit.win).

```bash
gpg --import chollatis-bitcoiner-pubkey.asc
gpg --verify SHA256SUMS.asc SHA256SUMS      # must say "Good signature" + the fingerprint above
sha256sum -c SHA256SUMS                     # must say "SegWit-Paper-Wallet.html: OK"
```

| File | SHA-256 |
|---|---|
| `SegWit-Paper-Wallet.html` (v1.1.0) | `58146a5fa32342666e526a614aae8b146fdcef3065a6ebd3c6b4fac643b8a21f` |

Windows PowerShell: `Get-FileHash .\SegWit-Paper-Wallet.html -Algorithm SHA256`

### ❓ Troubleshooting

| Symptom | Fix |
|---|---|
| Nothing happens, or no buttons work | Set the Tor Browser Security Level to **Standard** and reload |
| Self-test failed | Do not use this copy. Download and verify it again |
| Network light is amber while offline | Some browsers always report "online". Trust the Tails network status |
| Wrong size on paper | Print at 100% with no margins |
| Sweep shows no balance | Set Script Type to Native Segwit (P2WPKH) |

---

## 🇹🇭 ภาษาไทย

### 📋 สรุปภาพรวม

| | |
|---|---|
| **ทำอะไร** | สร้าง Bitcoin paper wallet แบบ address เดียว คล้าย bitaddress.org แต่เป็น **Native SegWit (`bc1q…`)** |
| **รูปแบบ** | ไฟล์ HTML ไฟล์เดียว ราว 328 KB ไม่มีไลบรารี ไม่ใช้อินเทอร์เน็ต ฝังฟอนต์ไทยในตัว |
| **แหล่งสุ่ม** | ระบบ (CSPRNG), ลูกเต๋า D6, D16, เหรียญ หรือเมาส์ และผสมแบบ XOR ได้ |
| **กระดาษ** | 23 ลาย (พื้นฐาน 8 เทศกาล 11 โอกาสพิเศษ 4) ค่าเริ่มต้นเป็นสีส้มบิตคอยน์ 5 ขนาด ทั้ง A4 และ Letter พับแล้วกุญแจอยู่ในซอง |
| **การป้องกัน** | ล็อก BIP38 ได้ · ไฟล์ PDF เข้ารหัส AES-256 เสมอ · ปุ่ม 👁 แสดง/ซ่อนรหัสผ่าน |
| **ทดสอบตัวเอง** | 9 รายการทุกครั้งที่เปิด ถ้าไม่ผ่านจะสร้างกุญแจไม่ได้ |
| **ออกแบบมาเพื่อ** | Tails OS (Tor Browser) หรือเครื่องออฟไลน์ที่มีเบราว์เซอร์รุ่นใหม่ |

พัฒนาร่วมกับ Claude AI · ตรวจโดย Gemini AI · สร้างโดย [@chontit](https://github.com/chontit)

> ⚠️ **Paper wallet เหมาะกับคุณไหม** มีกุญแจเดียว address เดียว และไม่มี seed phrase เหมาะกับของขวัญ การสอน และเงินเก็บก้อนเล็ก ถ้าจำนวนมาก hardware wallet หรือ multisig ปลอดภัยกว่า

---

### ✨ แหล่งสุ่ม

| แหล่ง | ขั้นต่ำ | Entropy | วิธีสร้างกุญแจ |
|---|---|---|---|
| **ระบบ (CSPRNG)** | กดครั้งเดียว | 256 bit | ใช้ค่าจาก `crypto.getRandomValues` โดยตรง |
| **ลูกเต๋า 6 หน้า** | 100 ครั้ง | 258 bit | `SHA-256("ผลทอย")` |
| **ลูกเต๋า 16 หน้า** | 64 ครั้ง | 256 bit | `SHA-256("ผลทอย")` เป็น hex ตัวเล็ก |
| **เหรียญ** | 256 ครั้ง | 256 bit | `SHA-256("ผลโยน")` หัว = 1 |
| **เมาส์** | 512 จุด | ประมาณ 256 bit | `SHA-256(การเคลื่อนที่)` ผสม CSPRNG เป็นค่าเริ่มต้น |

ผลจากลูกเต๋าและเหรียญทวนเองได้ใน Terminal:

```bash
printf '%s' '143625…' | sha256sum     # ได้ private key แบบ hex ตรงกัน
```

ถ้าเปิด **ผสม (XOR)** กุญแจคือ `SHA-256(ผลทอย) XOR CSPRNG` และโปรแกรมแสดงให้เห็นทั้งสองค่า

### 📐 วิธีพับ

พิมพ์**หน้าเดียว** มี 4 ช่อง: ① หน้าหลัง ② Address ③ Private Key ④ ลายกันส่อง ([ดูภาพ](docs/fold-steps.png) · [แผ่นพิมพ์](docs/print-sheet.png))

1. ตัดตามเส้นประรอบนอก รวมปีกทากาว
2. พับช่อง ④ ขึ้นมาทับช่อง ③ ให้หน้าพิมพ์ประกบกัน
3. พับปีกสองข้างทับหลังช่อง ④ แล้วทากาว
4. พับช่อง ③+④ ไปไว้ด้านหลังช่อง ②
5. พับช่อง ① ปิดหลังสุดแล้วทากาว
6. ติดสติกเกอร์ทับวงกลมประ 3 จุด

ซ้อมพับแบบ 3 มิติในโปรแกรมก่อนได้ ขนาดเมื่อพับเสร็จมี 50×40, 55×55, 85.6×54 (เท่าบัตร ATM), 120×58 และ 140×62 มม.

---

### 🐧 เริ่มใช้บน Tails OS

**A. เตรียมไฟล์**
1. ดาวน์โหลด `SegWit-Paper-Wallet.html`, `SHA256SUMS`, `SHA256SUMS.asc` และ `chollatis-bitcoiner-pubkey.asc` จาก [release ล่าสุด](https://github.com/chontit/segwit-paper-wallet/releases/latest)
2. [ตรวจสอบไฟล์](#-ตรวจสอบไฟล์) แล้วคัดลอกใส่แฟลชไดรฟ์

**B. บูตแบบออฟไลน์**
1. ที่หน้า Welcome Screen เปิด **Additional Settings** แล้วเปิด **Offline Mode**
2. คัดลอกไฟล์ไปไว้ใน Home แล้วเปิดด้วย Tor Browser ถ้าถามให้เลือก **Start Tor Browser Offline**
3. ดูว่า **Self-test** ผ่าน 9/9 ถ้าหน้าไม่ทำงาน ให้ตั้ง Security Level เป็น **Standard**

**C. สร้างและพิมพ์**
1. เลือกแหล่งสุ่ม แล้วสร้าง Paper Wallet
2. ล็อกกุญแจด้วย BIP38 (ไม่บังคับ)
3. เลือกลาย ขนาด และใส่ข้อความ
4. พิมพ์แผ่น **SPECIMEN** ก่อน วัดเส้น 50 มม. ลองสแกน QR และซ้อมพับ
5. ติ๊ก checklist แล้วพิมพ์ของจริงด้วยเครื่องพิมพ์ USB ของตัวเองที่สเกล 100%
6. ในข้อ 5 ของโปรแกรม พิมพ์หรือสแกนกุญแจจากกระดาษ เพื่อยืนยันว่าได้ address เดียวกัน
7. ปิดเครื่อง Tails

> 💡 **ก่อนเก็บเงินจริง:** โอนยอดเล็ก ๆ เข้า แล้ว sweep ออกให้ครบรอบก่อน จากนั้นสร้างใบใหม่สำหรับใช้จริง

---

### 🔒 รหัสผ่าน 2 แบบ ไม่เหมือนกัน

| | BIP38 | รหัสไฟล์ PDF |
|---|---|---|
| **ป้องกัน** | ตัว private key | เฉพาะไฟล์ PDF |
| **บนกระดาษที่พิมพ์** | ยังล็อกอยู่ (`6P…`) | ไม่ล็อก อ่านกุญแจได้เลย |
| **บังคับไหม** | ไม่บังคับ | บังคับเมื่อบันทึก PDF |
| **ความยาวขั้นต่ำ** | ไม่กำหนด รหัสสั้นต้องติ๊กยืนยันความเสี่ยง และโปรแกรมบอกว่าเดาได้เร็วแค่ไหน | 12 ตัวอักษร |
| **ถ้าลืม** | เหรียญหายถาวร | เปิดไฟล์ไม่ได้ |

- **Save to PDF** ของเบราว์เซอร์ไม่มีรหัสผ่าน ให้ใช้ปุ่มบันทึก PDF ในโปรแกรมแทน
- รหัส PDF ถูกเดาได้เร็วกว่า BIP38 มาก ควรใช้รหัสที่โปรแกรมสุ่มให้
- อย่าเปิดไฟล์ PDF บนเครื่องคนอื่นหรือที่ร้านพิมพ์

### 💰 ดูยอดและย้ายเหรียญ

- **ดูยอด:** สแกน **Address** (`bc1q…`) เข้า BlueWallet หรือ Sparrow แบบ watch-only ส่วน Public Key ใช้กับ BlueWallet ไม่ได้
- **ย้ายออก:** ใน Sparrow ใช้ **Tools → Sweep Private Key** แล้วตั้ง **Script Type เป็น Native Segwit (P2WPKH)** ค่าเริ่มต้นคือ P2PKH ซึ่งจะมองไม่เห็นยอด
- ย้ายออกทั้งหมดในครั้งเดียว แล้วเลิกใช้กระดาษใบนั้น

---

### 🧪 ผลทดสอบ

| รายการ | ผล |
|---|---|
| คำนวณ 3,000 รายการ (1,500 กุญแจ ทั้ง mainnet และ testnet) เทียบ `@noble/curves` และ `@scure/btc-signer` | ตรงทั้งหมด |
| BIP38 กับ test vector ทางการ และถอดด้วยไลบรารี `bip38` ของ npm | ตรงทั้งหมด |
| QR 1,200 ภาพ เทียบทีละช่องกับไลบรารี `qrcode` ของ npm | ตรงทั้งหมด |
| แผ่นพิมพ์ 470 แผ่น (A4 และ Letter ครบทุกลาย ทุกขนาด) แล้วอ่าน QR กลับ | อ่านได้ครบ |
| PDF เข้ารหัส 230 ไฟล์ (ครบทุกลาย ทุกขนาด) เปิดด้วย PDFium แล้วอ่าน QR กลับ | อ่านได้ครบ |
| ไฟล์ตัวอย่าง 1 ไฟล์ เปิดด้วย qpdf, Poppler, MuPDF และ pdf.js | รหัสถูกเปิดได้ รหัสผิดหรือว่างเปิดไม่ได้ |
| อักษรไทย 3,332 รูปแบบต่อฟอนต์ เทียบ HarfBuzz | ตรงทั้งหมด |

ทดสอบบน Firefox 140 ESR ซึ่งเป็นฐานของ Tor Browser โดยเปิดโหมดกัน fingerprint

**ยังไม่ได้ทดสอบ:** Tails จริง เครื่องพิมพ์จริง และการ sweep ครบรอบด้วย Sparrow แจ้งผลได้ที่ Issues

### ⚠️ ข้อจำกัด

- ตรวจโดย AI (Gemini 5 รอบ) เท่านั้น ยังไม่ได้ตรวจโดยผู้เชี่ยวชาญด้านความปลอดภัย ดู [AUDIT-RESPONSE.md](AUDIT-RESPONSE.md)
- JavaScript ลบข้อมูลลับออกจากหน่วยความจำได้ไม่แน่นอน ต้องปิดเครื่อง Tails หลังใช้
- PDF รองรับเฉพาะอักษรไทยและละติน ไม่รองรับ emoji และ `₿`
- การพิมพ์ Public Key ไว้ด้านนอกทำให้เสียชั้น hash ที่ซ่อนไว้ จึงไม่ได้เปิดเป็นค่าเริ่มต้น

ดูรายละเอียดภัยคุกคามทั้งหมดที่ [SECURITY.md](SECURITY.md)

---

### 🔐 ตรวจสอบไฟล์

```
Chollatis Maneewong - Bitcoiner <chon_tit@hotmail.com>
Fingerprint: EEFC F3F0 928D 0199 BA7E  56EC 2DB5 4085 AB23 3A47
```

เทียบ fingerprint กับแหล่งที่สองด้วย เช่น [learning.chontit.win](https://learning.chontit.win)

```bash
gpg --import chollatis-bitcoiner-pubkey.asc
gpg --verify SHA256SUMS.asc SHA256SUMS      # ต้องขึ้น Good signature และ fingerprint ตรงกับด้านบน
sha256sum -c SHA256SUMS                     # ต้องขึ้น SegWit-Paper-Wallet.html: OK
```

SHA-256 ของ v1.1.0: `58146a5fa32342666e526a614aae8b146fdcef3065a6ebd3c6b4fac643b8a21f`

### ❓ แก้ปัญหา

| อาการ | วิธีแก้ |
|---|---|
| กดปุ่มแล้วไม่มีอะไรเกิดขึ้น | ตั้ง Security Level ของ Tor Browser เป็น **Standard** แล้วโหลดใหม่ |
| Self-test ไม่ผ่าน | ห้ามใช้ไฟล์นี้ ดาวน์โหลดและตรวจสอบใหม่ |
| ไฟเครือข่ายเป็นสีเหลืองทั้งที่ออฟไลน์ | เบราว์เซอร์บางตัวรายงานว่าออนไลน์ตลอด ให้ดูสถานะของ Tails เป็นหลัก |
| พิมพ์แล้วขนาดไม่ตรง | พิมพ์ที่ 100% และไม่มีขอบ |
| Sweep แล้วไม่เห็นยอด | ตั้ง Script Type เป็น Native Segwit (P2WPKH) |

---

### 🤝 Credits

- **Author:** [Chollatis Bitcoiner](https://github.com/chontit)
- **AI co-pilot:** designed and built with Claude (Anthropic)
- **Review:** Gemini (Google), see [AUDIT-RESPONSE.md](AUDIT-RESPONSE.md)
- **Fonts:** Cadson Demak and IBM, see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)

MIT License · © 2026 Chollatis Bitcoiner. | Don't Trust, Verify. Powered by Claude AI
