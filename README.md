# Kit Sentimen Ritel IDX

Paket gratis untuk membaca sentimen forum saham Stockbit: empat prompt AI siap salin, kamus slang pasar modal Indonesia, dan ekstensi Chrome untuk menyalin obrolan Stream. Untuk trader ritel yang ingin menyaring akun promosi atau pom-pom dan menilai mood forum sebelum membeli. Dibuat oleh Lotmetrik Research. Tidak terafiliasi dengan PT Stockbit Sekuritas Digital.

**Coba langsung: https://alfin.is-a.dev/stockbit-sentimen/**

## Isi repo

- `index.html`: halaman landing (satu file, dihosting di GitHub Pages).
- `kit-sentimen-ritel-bundle.zip`: bundle berisi `Kit-Sentimen-Ritel.md` (panduan), `prompts.txt` (4 prompt: rangkuman sentimen, audit akun buzzer, lonjakan obrolan multi-hari, radar divergence mood vs harga), dan folder `extension/`.
- `extension.zip`: ekstensi Chrome (Manifest V3) versi 2.14.0 untuk Stockbit Stream, dipasang manual (sideload).

## Cara pakai

1. Unduh bundle dari halaman live atau dari repo ini.
2. Salin salah satu prompt dari `prompts.txt` ke ChatGPT, Claude, atau Gemini.
3. Tempel obrolan Stockbit di bawah tulisan `STREAM DATA:`, lalu kirim.

Untuk memasang ekstensi: ekstrak `extension.zip`, buka `chrome://extensions`, aktifkan Developer mode, lalu pilih Load unpacked dan arahkan ke folder hasil ekstrak. Ekstensi hanya berjalan di `stockbit.com` dan meminta izin `storage`.

## Catatan

Alat bantu riset dan informasi, bukan saran investasi. Hasil analisis AI bisa keliru. Halaman landing tidak memuat skrip pelacak pengunjung.

## Terkait

Bagian dari ekosistem Lotmetrik: `lotmetrik-des`, `right-issue`.

## Lisensi

[MIT](LICENSE)
