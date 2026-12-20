# Security Policy

## Reporting a vulnerability · แจ้งช่องโหว่
Please use **Security → Report a vulnerability** on this repository. Do not open a public issue for anything that could expose someone's coins. Never send a real private key.

กรุณาแจ้งผ่าน **Security → Report a vulnerability** อย่าเปิด issue สาธารณะในเรื่องที่อาจทำให้เหรียญของผู้อื่นเสี่ยง และอย่าส่ง private key จริงมา

## Threat model

| Threat | Protected? |
|---|---|
| Page tries to send the key over the network | ✅ CSP blocks fetch, XHR, WebSocket, images and forms. Offline Mode is still the real guarantee |
| Using the website version by mistake | ✅ Demo only. Real printing and PDF export are disabled |
| Weak or repeated dice input | ✅ Minimum counts, plus checks that block extreme bias and repeating patterns |
| Someone glancing at your screen | ✅ The private key is hidden until you choose to show it |
| Holding the folded paper up to light | ⚠️ Made harder by the noise panel. Not a guarantee |
| Opening the envelope unnoticed | ⚠️ Only as good as your glue and stickers |
| Lost or photographed paper | ⚠️ Only if locked with BIP38 and a strong password |
| Stolen PDF file | ⚠️ Depends on password strength. PDF hashing is much faster to guess than BIP38 |
| Malware on the computer, or a tampered copy of this file | ❌ Use Tails, and verify the PGP signature |
| Printer or print shop keeping a copy | ❌ Use your own USB printer |
| Secrets left in RAM | ❌ JavaScript cannot erase strings reliably. Shut Tails down |
