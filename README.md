# LEXXY STORE.ID – AI Auto Clicker Voice

Kotlin + Jetpack Compose, minSdk 26, targetSdk 34.

## Build APK
- GitHub: upload semua file → tab Actions → "Build APK" → unduh artifact `LEXXY-STORE-ID-debug`.
- Android Studio: Open folder ini → Build > Build APK(s). (Buat wrapper: `gradle wrapper --gradle-version 8.7`)

## Cara pakai
1. Buka app → Persiapan izin: Mikrofon, Tangkap layar, Accessibility (aktifkan "LEXXY STORE.ID Auto Clicker"), Tampil di atas aplikasi lain.
2. Aktifkan kontrol mengambang, lalu AI Voice Call.
3. Pindah ke aplikasi target. Katakan: "Cari tombol Mulai Pertandingan", "Cari tombol Cari", "Ulangi terus", "Berhenti".
4. Tombol STOP merah di panel mengambang = darurat.

## Struktur
- `voice/` sesi suara (SpeechRecognizer kontinu + TTS)
- `ai/` parser perintah lokal + AI Cloud
- `screen/` MediaProjection + ML Kit OCR
- `click/` Accessibility tap + mesin otomatisasi (verifikasi target, ulang, stop)
- `floating/` overlay kontrol
- `data/` Room riwayat

## Pembaruan
- Otak AI gabungan: Claude, GPT, Grok (Pengaturan). Gagal satu -> pindah ke berikutnya.
- Perintah: "cari tombol mulai dan klik 10 kali", "klik tengah layar", "scroll ke bawah", "kembali", "layar utama", "lupakan tombol X".
- Tombol yang pernah ditemukan diingat (nama + posisi + sidik gambar) dan dicek sebelum diklik.
- Mode lihat layar: jika OCR tidak menemukan teks, tangkapan layar dikirim ke AI (maks 1x per 20 detik per tombol).
