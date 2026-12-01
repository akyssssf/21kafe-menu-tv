# 21 Kafe — Menu TV

Halaman satu file yang memutar video menu secara terus-menerus (loop tanpa jeda), tanpa kontrol, siap untuk TV.

Video saat ini: edisi **21 × SOLU** (1920×1080, 1 menit 34 detik, tanpa audio): menu, iklan Aurora, lalu penutup SOLU. × 21.

## Pakai di TV
1. Buka alamat situs ini di browser TV / mini PC.
2. Klik sekali atau tekan **F** untuk layar penuh.
3. Tambahkan `?kiosk` di akhir alamat untuk menyembunyikan petunjuk di layar.

Chrome mode kios (otomatis, tanpa klik):
```
chrome --kiosk --autoplay-policy=no-user-gesture-required https://<username>.github.io/<repo>/?kiosk
```

## Perilaku
- Dua pemutar bergantian di frame terakhir, jadi tidak ada jeda saat video mengulang.
- Layar dijaga tetap menyala (Wake Lock) dan pemutaran dipulihkan otomatis jika macet atau koneksi putus.
- Halaman memuat ulang sendiri tiap 24 jam, jadi video baru yang di-deploy akan terpakai tanpa menyentuh TV.
- Layar vertikal memakai `menu-portrait.mp4` bila file itu ada; jika tidak, memakai `menu-landscape.mp4`.

## Ganti video
Timpa `menu-landscape.mp4` (H.264, tanpa audio, `-movflags +faststart`), naikkan `?v=` di `index.html` supaya cache browser tidak memakai video lama, lalu `git push`. GitHub Pages memperbarui situs otomatis.
