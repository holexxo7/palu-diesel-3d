# Palu Diesel — 3D Explainer

Web animasi 3D interaktif cara kerja **palu diesel** (diesel pile hammer), gaya explainer cerah, bahasa Indonesia, dioptimalkan buat HP portrait.

## Isi

Cerita eskalasi 8 babak auto-play dengan narasi karaoke kata-per-kata:

1. **Palu Paku** — memalu paku ke tanah itu gampang
2. **Tiang Pancang** — paku sebesar tiang gedung nggak gerak dipalu kecil
3. **Beban Crane** — cara lama: beban berat dijatuhkan, tapi lama
4. **Ide Tabung** — tabung + pemukul kayak piston di atas tiang
5. **Ledakan Solar** — udara terkompresi panas, solar meledak sendiri
6. **Memalu Sendiri** — ledakan mendorong tiang turun + pemukul terlempar naik
7. **Rel + Bantalan** — rel tegak pemandu + bantalan kayu
8. **Tanah Keras** — tiang masuk sampai tanah keras

## Fitur

- Model 3D lokasi konstruksi: tanah cutaway berlapis, gedung latar, crane biru/kuning, tiang pancang, tabung palu diesel + pemukul bergerak, pekerja helm putih
- Kilatan ledakan, partikel debu/asap, getaran kamera pas pukulan
- HUD: judul + badge 3D EXPLAINER, kedalaman tiang, bar tenaga/kecepatan
- Scrubber babak, tombol lompat babak, Pause/Play, kecepatan 0.5×/1×/2×
- Tombol Label nama bagian, SFX sintetis Web Audio (tok + ledakan), Auto Cam per babak
- Orbit seret + cubit zoom (sentuh), scroll zoom (desktop)

## Cara jalanin

Satu file `index.html`, Three.js dimuat dari CDN — butuh internet pas dibuka. Tinggal host statis (mis. GitHub Pages) atau buka lewat server lokal.

Catatan: SFX baru bunyi setelah tombol SFX dinyalakan (aturan autoplay browser).
