---
name: prompt-video-satu-paste
description: Menulis prompt video AI (Veo, Flow, dan sejenisnya) lengkap dalam satu kali paste, dengan karakter konsisten antar adegan. Pakai saat pengguna minta prompt video, spek video AI, atau prompt presenter produk.
---

# Prompt Video Satu Paste

Prompt video yang bagus ditulis sekali jalan, bukan per adegan terpisah. Formatnya:

```
[FORMAT] Video vertikal 9:16, durasi [X] detik, gaya [realistis/kartun], bahasa [Indonesia].

CHARACTER LOCK: [deskripsi karakter persis: usia, wajah, rambut, pakaian, aksesori.
Ulangi persis sama di setiap adegan, jangan berubah.]

ADEGAN 1 (0-8 detik): [tempat, aksi, kamera, dialog persis yang diucapkan]
ADEGAN 2 (8-16 detik): [lanjutan aksi, dialog]
ADEGAN 3 (16-24 detik): [penutup + ajakan]

ACTING & TONE: [ekspresi, energi, gaya bicara]

NEGATIVE PROMPT: [yang tidak boleh muncul: teks acak, watermark, wajah berubah,
tangan cacat, produk berubah bentuk]
```

## Aturan penting

1. **Satu adegan maksimal 8 detik** untuk model video umum. Video 24 detik = 3 adegan.
2. **Karakter dikunci dengan deskripsi yang sama persis** di semua adegan. Lebih kuat lagi kalau ada foto referensi karakter.
3. **Dialog ditulis persis** dalam tanda kutip, pendek, satu kalimat per adegan.
4. **Angka dan harga jangan diucapkan model** — sering salah. Tampilkan sebagai teks yang ditempel saat editing, atau dubbing terpisah.
5. **Teks di layar jangan minta ke model** — hasilnya acak. Tempel teks asli saat editing.
6. **Produk harus disebut bentuk dan warnanya persis** di tiap adegan, kalau tidak bentuknya berubah-ubah.
7. Nyatakan total durasi dan jumlah adegan di awal sebelum pengguna generate, supaya kredit tidak terbuang.
