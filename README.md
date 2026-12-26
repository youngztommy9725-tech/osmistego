# OSMI STEGO

100% client-side **AES-256-GCM + PNG LSB Steganography** studio. Hide encrypted text or small files directly inside lossless PNG pixels with zero server uploads (`0 KB sent`).

- Live App: https://osmistego.vercel.app
- Crypto: WebCrypto `PBKDF2-SHA256` (200,000 iterations) + `AES-256-GCM`
- Embedding: 1-bit RGB LSB on opaque `<canvas>` -> lossless PNG export
- Header format: `OSTG` (4B) + `ver` (1B) + `salt` (16B) + `iv` (12B) + `len` (4B) + `ciphertext`
- Zero dependencies · Zero telemetry · MIT License
