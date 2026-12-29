# Hitung Mundur Tahun Baru

Halaman hitung mundur ke tahun baru, lengkap dengan kembang api di atas atap kampung tepat tengah malam. Semuanya ada di satu file `index.html`: tanpa library, tanpa proses build, dan bisa dibuka tanpa internet.

**Buka di sini: <https://homepage408.github.io/countdown/>**

## Fitur

- Angka hitung mundur digambar seperti goresan kembang api tangan.
- Sepuluh detik terakhir tampil besar, lalu kembang api meledak tepat pukul 00.00.00.
- Ketuk atau klik langit untuk menyalakan kembang api sendiri.
- Suara dibuat langsung di browser, tanpa file audio. Awalnya mati; nyalakan lewat tombol **Nyalakan suara**.
- Ada mode layar penuh, dan layar dijaga tetap menyala di browser yang mendukung.
- Tahun tujuan dihitung otomatis, jadi bisa dipakai lagi tahun depan.
- Animasi dikurangi kalau perangkat memakai setelan *reduced motion*.

Waktunya mengikuti jam perangkat pengunjung, jadi WIB, WITA, dan WIT masing-masing mendapat tengah malamnya sendiri. Ucapan tahun baru tampil sepanjang 1 Januari.

## Cara menjalankan

Buka `index.html` di browser.

```bash
git clone https://github.com/homepage408/countdown.git
cd countdown
xdg-open index.html   # Linux; di macOS pakai `open`, di Windows klik dua kali filenya
```

## Melihat kembang api sekarang

Tambahkan `?tes` di akhir alamat, misalnya <https://homepage408.github.io/countdown/?tes> atau `index.html?tes`. Hitungan akan mulai dari 14 detik sebelum tengah malam. `?test`, `#tes`, dan `#test` juga bisa.

## Mengganti teks

Ubah objek `TEKS` di bagian awal `<script>` dalam `index.html`:

```js
const TEKS = {
  judulPesta: 'Selamat tahun baru!',
  ucapan: 'Semoga tahun ini penuh kabar baik.',
};
```

## Lisensi

Kode berlisensi [MIT](LICENSE).

Font yang ditanam di `index.html`, yaitu Shrikhand dan Plus Jakarta Sans, tidak termasuk lisensi MIT. Keduanya memakai [SIL Open Font License 1.1](https://openfontlicense.org).
