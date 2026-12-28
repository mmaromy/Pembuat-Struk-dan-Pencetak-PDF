# Pembuat Struk dan Pencetak PDF

Aplikasi web satu file untuk membuat struk dan mencetak PDF ke printer thermal Bluetooth 58 mm / 80 mm.

## Fitur

### Receipt Editor
- 5 slot template yang bisa disimpan, dihapus, diimpor, dan diekspor (`.db`)
- Blok: logo, gambar, teks, kiri–kanan, daftar item, tanggal & jam manual, garis, blank space
- Urutan blok bisa diseret
- Ukuran font dan jarak bisa diisi desimal
- Preview dengan zoom dan geser

### PDF Printer
- Upload hingga 30 file PDF
- Preview, hapus, dan cetak sekaligus

## Cara Pakai
1. Buka aplikasi di Chrome atau Edge (Android atau desktop).
2. Nyalakan printer dan Bluetooth.
3. Klik **Hubungkan printer**, lalu pilih printer Anda.
4. Pilih menu, siapkan struk atau PDF, lalu klik **Cetak**.

## Catatan
- Web Bluetooth membutuhkan HTTPS atau localhost.
- iPhone/iPad tidak didukung oleh Safari.
- Menu PDF membutuhkan internet untuk memuat PDF.js.
- File `.db` berisi data JSON, bukan database SQLite.
