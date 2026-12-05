# Rencana perapian UI: tahap lanjutan

Urutan sengaja dari yang paling terasa di layar proyektor ke yang paling kecil dampaknya.

## Checklist

### Langkah 1: angka sumbu dan auto-fit layar penuh
- [x] Angka sumbu 10px jadi 12px di 13 simulasi
- [x] Angka sumbu 12px di `materi/labs/jxg.ts` (Materi)
- [x] Angka sumbu 12px di `slides/common/core.tsx` (Slide)
- [x] Label "pusat" Transformasi 11px jadi 12px
- [x] Auto-fit skala saat masuk/keluar layar penuh (`useJsxBoard.ts`)
- [ ] Uji di browser: Transformasi layar penuh, segitiga lebih besar; keluar, kembali seperti awal
- [ ] Uji di browser: angka sumbu Fungsi Kuadrat lebih jelas

### Langkah 2: pemutar animasi Transformasi
- [x] Gaya inline pemutar dipindah ke `TransformationSimulation.css`
- [x] Bar menempel di dasar grafik, tidak menutupi bidang koordinat
- [x] Grafik dan tombol zoom naik setinggi bar (`--tf-player-h`)
- [x] Caption 11px jadi 12px
- [x] Tombol kecepatan setinggi tombol play
- [ ] Uji di browser: Mainkan, layar penuh, HP lanskap

### Langkah 3: tombol toolbar, satu gaya
- [x] `--sim-btn` dan `--sim-fab` satu nilai: 34px (dasar), 28px (layar pendek), 40px (desktop), 44px (tablet sentuh)
- [x] Token baru `--sim-ctl` untuk tinggi kontrol panel: 36px, desktop 38px, tablet sentuh 42px
- [x] Dua keadaan saja: hover = abu muda (`--sim-surface-alt`), aktif = oat (`--sim-primary-soft`). Berlaku di `.sim-btn`, `.sim-fab`, `.sim-text-btn`
- [x] Segmen `±0.2 / ±0.5 / ±1` (`.sim-seg`): satu bar berlatar oat, pilihan aktif putih bergaris
- [x] Varian `--kinds` dan tab `aria-pressed` tidak diubah tampilannya
- [x] Tinggi `.sim-text-btn`, `.sim-seg__btn`, `.sim-input` ikut `--sim-ctl`
- [x] Border `.sim-chip` ikut `--sim-border`
- [x] Radius: tidak ada angka langsung di CSS simulasi (hanya `50%` dan `0`), semua ikut `--sim-radius`
- [ ] Uji di browser: Fungsi Kuadrat, Transformasi, Lingkaran, Irisan Kerucut (varian `--kinds`)
- [ ] Uji di browser: tab Titik/Langkah/Hasil di Transformasi masih jelas saat aktif
- [ ] Uji di tablet atau emulasi sentuh: tombol 44px tidak memotong bilah atas

### Langkah 4: header dan link Classroom
- [x] Token `--header-h: 56px` di `tokens.css` (satu sumber). Header dulu 64px mobile, 68px desktop
- [x] `SiteHeader.css`: tinggi header dan tautan desktop ikut `--header-h`
- [x] Bilah menempel ikut token: `.mt-mobilebar` (`pembaca.css`), `--stick` (`hp-slider.css`, 2 tempat), `--nav-h` Materi (`dasar-tombol.css`)
- [x] `--nav-h` Latihan (2 file) jadi `--header-h + 8px`
- [x] Link Classroom dihapus (`SimulationPage.tsx`) beserta CSS `.sp-classroom-link`
- [ ] Uji di browser desktop dan HP: header 56px, garis oranye menu aktif masih di dasar header
- [ ] Uji Materi: bilah bab dan papan lab menempel tepat di bawah header, tanpa celah atau tumpang tindih
- [ ] Uji Materi desktop: rail kiri menempel di bawah header
- [ ] Uji Latihan: klik tautan anchor ke katalog, judul tidak tertutup header
- [ ] Opsional (belum dikerjakan): header sembunyi saat scroll turun

### Langkah 5: bersih-bersih
- [x] Token baru: `--text-2xl` (24px), `--text-3xl` (32px), `--radius-xl` (24px)
- [x] Font px di luar skala (24, 26, 30, 32px) di 7 file halaman diganti token. Slide presentasi dikecualikan
- [x] Radius px di luar skala (8, 12, 24px) di 5 file diganti token. Slide dan vendor dikecualikan
- [x] Semua hex di luar `tokens.css` diganti `var(--color-*)`. Sisa hex hanya di `tokens.css` dan `jsxgraph.css` (vendor)
- [x] Token baru untuk warna: `--color-warn*`, `--color-amber`, `--color-violet-*`
- [x] Stylelint: `font-size` dan `border-radius` dalam px tunggal sekarang error (kecuali slide dan `jsxgraph.css`)
- [ ] `npm run lint:css` lolos (belum dijalankan; konfigurasi stylelint baru)
- [ ] Uji di browser: Landing, Latihan (katalog), Website, Toko, kartu CP, Materi (kotak Konsep/Awas, cek poin, tabel selisih)

### Belum diputuskan
- [ ] Kotak awal Transformasi `[-10, 10, 10, -10]`, perlu dirapatkan?
- [ ] Grid kecil terlalu padat di layar penuh
- [ ] Tampilan 375px: panel jadi bottom sheet

### Sebelum deploy
- [ ] `npm run check` (lint, stylelint, prettier, tsc). Belum pernah dijalankan untuk langkah 1 sampai 5.

---

## Catatan langkah yang sudah dikerjakan

### Langkah 1
- `simulation/common/hooks/useJsxBoard.ts`: saat masuk atau keluar layar penuh (kelas `.is-fs`), skala ikut ukuran kontainer. Isi yang terlihat tetap sama, hanya lebih besar. Ubah ukuran jendela dan putar layar tetap menjaga skala.

### Langkah 2
- Pemutar menempel di dasar grafik. `.sim-board` dan `.sim-fabs` naik setinggi pemutar lewat `--tf-player-h`.
- Pakai `:has()`. Firefox di bawah 121: bar menimpa grafik seperti dulu, tidak rusak.

### Langkah 3
- `bilah-panel.css`, `tata-letak.css`: tinggi tombol bilah atas dan tombol zoom sama. Token `--sim-ctl` baru.
- `panggung.css`: tombol zoom hover abu muda, aktif oat (dulu hover dan aktif sama, tidak bisa dibedakan). `.sim-text-btn` hover abu muda, tidak lagi terlihat seperti aktif.
- `widget.css`: `.sim-seg` jadi satu bar lewat selector `:not(.sim-seg--kinds)`. Tab `aria-pressed` dapat aturan sendiri supaya tetap aksen penuh.
- `tambahan.css`: isian dan chip ikut token.

Risiko yang perlu dicek mata:
- Segmen dengan label panjang yang turun baris: latar oat membungkus semua baris.
- Simulasi yang menimpa tinggi segmen sendiri (`BangunRuangSimulation/panel.css`, `CircleSectorSimulation.css`).
- Isian (`.sim-input`) di HP lanskap naik dari 32px ke 36px.

### Langkah 4
- Semua bilah menempel di bawah header membaca `--header-h`. Kalau tinggi header diubah lagi, ganti satu angka di `tokens.css`.
- Header turun dari 64px (mobile) dan 68px (desktop) ke 56px untuk semua ukuran layar.
- Perhitungan lama yang diganti: `--stick: 120px` (64 + 55) jadi `--header-h + 56px`; `--stick: 76px` jadi `--header-h + 8px`; `top: 64px` jadi `var(--header-h)`; `--nav-h: 68px` jadi `var(--header-h)`.
- Tautan Classroom dihapus total (JSX dan CSS). Tidak ada sisa referensi `classroom` di `src`.

---

### Langkah 5
- Font: `24px` jadi `--text-2xl` (4 tempat), `26px` jadi `--text-2xl` (turun 2px, 2 tempat), `30px` dan `32px` jadi `--text-3xl` (30 naik 2px).
- Radius: `24px` (layar memuat) jadi `--radius-xl`; `8px` dan `12px` jadi `--radius-md` (10px, sama dengan wadah induknya di Materi); `4px` jadi `--radius-xs`.
- Warna, perubahan yang terlihat sedikit:
  - `#b4491f` jadi `--color-accent-strong` (`#ae5630`).
  - `#b45309` jadi `--color-warn` (`#92400e`, lebih gelap).
  - `#eaf6ee` jadi `--color-ok-bg` (`#f1f4e8`, hijau zaitun, bukan mint).
  - `#fffdfb` jadi putih murni.
  - `#dfe6cd` jadi `--color-ok-line`.
  - `#dcd9cd`, `#e3e0d4`, `#ddd9cc` jadi `--color-line-strong` (`#d6d4c9`).
  - Border tombol langkah `+/-` slider (`#c4c2b8`) jadi `--sim-border`, sedikit lebih terang.
- `var(--sim-accent, #2f4f66)` dan `var(--sim-accent, #262624)` jadi `var(--sim-accent)`: `.sim` selalu mendefinisikannya.
- Dikecualikan dengan sengaja: `src/slides/styles/*.css` (kanvas presentasi punya skala font dan radius sendiri, untuk proyektor) dan `styles/jsxgraph.css` (salinan vendor).
- Penjaga: `.stylelintrc.json` menandai `font-size: Npx` dan `border-radius: Npx` sebagai error di luar pengecualian di atas. Kalau muncul peringatan pada CSS baru, pakai token. Kalau memang perlu angka khusus, tulis `stylelint-disable` dengan alasan.

---

## Catatan yang belum diputuskan

- Kotak awal Transformasi `[-10, 10, 10, -10]` (`TransformationSimulation.tsx`, `initialBox`). Kalau segitiga masih terasa kecil setelah auto-fit, rapatkan ke `[-6, 6, 6, -6]`. Ini isi materi, jadi putuskan dulu.
- Grid kecil terlalu padat di layar penuh. Opsi: `minorTicks: 0` saat layar penuh, atau turunkan opacity garis grid kecil.
- Cek tampilan 375px (HP): panel parameter jadi bottom sheet.
- Header sembunyi saat scroll turun di halaman simulasi (opsional dari langkah 4).
