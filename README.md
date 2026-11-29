# Che Magz blog — versi slim + Kalkulator (9 kalkulator)

Paket upload GitHub Pages ini = versi slim sebelumnya (2 file) **ditambah Kalkulator ke-7:
Line Sizing & Pressure Drop, ke-8: Flare KO Drum, dan ke-9: Separator Vertikal**,
dibangun dari file-file perhitungan yang Alvin kirim.

## Isi paket
- `index.html` — arsip 250 postingan + tab Kalkulator (sekarang 9 kalkulator) + placeholder thumbnail
- `assets/placeholder.jpg` — satu gambar generik #FFC100 untuk semua kartu postingan

## Kalkulator 7: Line Sizing & ΔP — apa yang dihitung
Sama persis dengan sheet 1 “Hydraulic Line Sizing Prototype”:
- NPS + schedule → ID dari tabel ASME B36.10M (OD − 2×tebal dinding), 36 ukuran ⅛″–48″
- Laju alir massa → kecepatan, Re, rezim (laminar / transisi / turbulen)
- Faktor gesekan: Colebrook (iterasi dari tebakan Swamee–Jain, interpolasi di zona transisi
  seperti di sheet) atau Churchill (1977)
- Fitting: metode Darby 3-K (K = K1/Re + K∞·(1+Kd/Dn^0,3)) + K tetap Borda-Carnot/Crane
  untuk entrance/exit/enlargement/contraction — jumlah awal = kolom Prototype di sheet
- ΔP total = ΔP gesek + fitting + head statis (ρgΔz) + perubahan velocity head (reducer hilir opsional)

## Verifikasi (12 Nov 2026, dihitung independen dari rumus sheet)
Contoh prototype — 3″ Sch 60, air 30.000 kg/jam, ρ=1000, μ=1 cP, L=100 m, ε=0,045 mm,
Δz=10 m, reducer hilir 2″, fitting: 1 elbow threaded LR + 1 bend 180° + 1 tee branch +
1 butterfly valve:
- v = 1,343 m/s · Re = 119.351 (turbulen) · f = 0,01994 · ΣK = 4,988
- ΔP gesek = 0,247 bar · statis = 0,981 bar · velocity head = −0,034 bar
- **ΔP total = 1,195 bar — sama persis dengan spreadsheet.**

## Peringatan yang ikut dibangun (quirk dari sheet-nya)
Schedule 60 **tidak diproduksi untuk 3″** (tebal dinding = 0 di tabel) — jadi contoh di atas
menghitung ID = OD (88,9 mm). Kalkulator memberi peringatan jelas kalau NPS + schedule
yang dipilih tidak ada di tabel, supaya tidak dikira ukuran nyata.

## Yang TIDAK ikut (sheet 2)
Sheet 2 “Hydraulic Calculation” (proyek Timas–Balongan) tidak dijadikan kalkulator: itu
lembar cek proyek multi-jalur dengan kriteria sendiri (batas dP/100 m = 0,352 bar/100 m,
batas kecepatan maks C/√ρ) dan hanya kolom D yang lolos — kolom E–H aslinya gagal total
(997 t/jam lewat pipa 3″). Kalkulator baru menampilkan ΔP/100 m sebagai output, dengan
catatan bahwa 0,352 bar/100 m adalah kriteria proyek itu, bukan batas universal.

## Cara upload (sama seperti versi slim)
1. Download & extract zip ini → dapat `index.html` + folder `assets`.
2. Di repo https://github.com/alphaxeros/CheMagz : **Add file → Upload files**,
   drag-drop `index.html` dan folder `assets` sekaligus, **Commit changes**.
   (Upload ini menimpa `index.html` lama — thumbnail jadi tampil, dan Kalkulator ke-8 dan ke-9 muncul.
   100 file JPG yang dulu nyasar di root repo boleh dibiarkan, tidak mengganggu.)
3. Tunggu 1–2 menit, buka https://alphaxeros.github.io/CheMagz/ → cek tab Kalkulator →
   “Flare KO Drum” dan “Separator Vertikal”.

## Catatan
- Arsip 250 postingan tidak diubah; hanya tab Kalkulator yang bertambah satu panel.
- Link zip slim lama (113 KB) kedaluwarsa 13 Nov 2026 pukul 16.19 WIB — pakai zip baru ini.
- Hasil kalkulator untuk belajar / estimasi awal, bukan desain pabrik atau keputusan keselamatan.

## Perbaikan 2026-11-13 (v2)
- Panel Line Sizing sempat tidak muncul: tag penutup panel Neraca hilang, jadi panel Line Sizing terjebak di dalam panel Neraca. Diperbaiki: tag penutup dikembalikan, ketujuh panel kini sejajar.
- Dropdown NPS/Schedule dan tabel fitting sempat kosong + tombol Hitung tidak bereaksi: seluruh kode kalkulator #7 ternyata terjebak di dalam fungsi tombol "Hitung" Neraca (kurung penutupnya hilang), jadi kode itu baru jalan kalau tombol Neraca diklik dulu. Diperbaiki: kurung penutup dikembalikan ke akhir handler Neraca. Terverifikasi end-to-end di browser uji: dropdown terisi (36 NPS, 14 schedule, 23 baris fitting), nilai default 3" Sch 60 + reducer 2", Hitung → ΔP total = 1,1945 bar, tanpa error. Kalkulator lain (termasuk Neraca) tetap berfungsi.

## Perubahan 2026-11-21 (v4): arsip jadi list tanpa gambar + poster acara dipisah
- **Zip ini (v4) menggantikan v3** — isinya sama (9 kalkulator Aptos, UI Inggris) plus perubahan arsip
  di bawah. Jangan upload zip v1/v2/v3 lagi.
- **Arsip carousel kini tampil sebagai list, tanpa gambar di awal tiap kartu** — tiap baris hanya
  kategori + tanggal + jenis media, judul (link ke Instagram), dan kutipan 2 baris, dipisah garis
  tipis. Gambar sampul yang tadinya placeholder kuning yang sama di semua kartu sudah dihapus
  dari markup maupun CSS. Efek samping yang bagus: **masalah thumbnail kosong selesai dengan
  sendirinya** — tidak ada lagi gambar yang dicari di `assets/`, jadi fix placeholder.jpg
  (hapus di root, upload ke `assets/`) sudah tidak diperlukan. File `assets/placeholder.jpg`
  masih ikut di zip tapi tidak dipakai lagi.
- **Konten poster acara dipisah ke kategori sendiri "Event Posters"** (chip filter baru di ujung
  baris filter, 11 postingan): ISO TRAINING 2026; Open Pre-Order Merchandise CheMagz; PROCESS
  SYSTEM ENGINEERING COMPETITION REGISTRATION; CALIBER 2026; Process Safety Engineering Series;
  EXCHANGER Oleochemical; EXCHANGER Petrochemical; kelas Pump Sizing Oil & Gas; training Process
  Safety 4 hari; training HYSYS 5 hari; dummy book "Be a Chemical Engineer, Why Not?".
  Kategori lama mereka berkurang sesuai itu (Career & Campus 27→23, Desain 30→28, Process Safety
  20→18, Chemical Engineering Fundamentals 99→98, P&ID & Instrumentation 10→9, Industry &
  Technology 18→17). Total tetap 250 postingan; filter lain, pencarian, dan "Load 24 more" jalan
  seperti biasa. Kalau ada yang harusnya balik ke kategori lama, tinggal sebut judulnya.
- Terverifikasi end-to-end di browser uji (37 cek UI + 64 cek kalkulator): kartu tanpa `<img>`,
  filter Event Posters = 11 postingan, Career & Campus = 23, All = 250, dan semua nilai kalkulator
  tetap sama (KO D = 650 mm, VS D = 600 mm, Line Sizing ΔP = 1,1945 bar).

## Perubahan 2026-11-21 (v3): font Aptos + hasil & isian dikelompokkan ala CheCalc
- **Zip ini (v3) menggantikan v2** — isinya sama (9 kalkulator, UI Inggris) plus perubahan di bawah.
  Jangan upload zip v1/v2 lagi.
- **Font isi kalkulator jadi Aptos** (semua 9 kalkulator: judul panel, label isian, input,
  tombol, hasil, dan pill rumus). Catatan jujur: Aptos itu font Microsoft, bukan font web —
  situs memakai stack `Aptos, "Segoe UI", system-ui, sans-serif`, jadi di laptop Windows/Office
  tampil Aptos beneran, di perangkat lain jatuh ke font sans mirip Aptos (Segoe UI / bawaan sistem).
- **Summary jawaban dirapikan, mengacu ke pola CheCalc (starter pack):** hasil KO Drum (30 baris),
  Separator Vertikal (28 baris), dan Line Sizing (13 baris) yang tadinya satu grid ubin tanpa
  sekat kini dikelompokkan dengan sub-judul — mis. KO: Aliran masuk / Souders–Brown /
  Settling droplet / Nozzle / Level & waktu tinggal; VS: Aliran masuk / Souders–Brown /
  Tinggi level / Tinggi bejana (T/T) / Nozzle; LS: Pipa & aliran / Pressure drop.
  Angkanya tidak ada yang diubah atau dibuang, hanya dikelompokkan.
- **Tab isian juga dikelompokkan:** KO: Kondisi operasi / Mode & ukuran bejana /
  Faktor K, droplet & nozzle / Nozzle — ND / Level instrumen & waktu tinggal; VS: Kondisi operasi /
  Mode & faktor K / Override RATING & geometri internal / Waktu holdup & celah level /
  Tinggi level yang dipakai / Nozzle — ND; LS: Pipa & aliran / Fitting. Semua sub-judul lama
  yang tadinya inline-style kini satu class `.calc-sub` yang konsisten.
- Terverifikasi end-to-end di browser uji (14 cek baru + 64 cek kalkulator + 32 cek UI Inggris):
  semua sub-judul dan grup hasil muncul sesuai urutan, dan nilai tetap sama
  (KO D = 650 mm, VS D = 600 mm, Line Sizing ΔP = 1,1945 bar).

## Perubahan 2026-11-21 (v2): UI situs berbahasa Inggris, Kalkulator tetap Indonesia
- **Zip ini (v2) menggantikan v1** — isinya sama (9 kalkulator) plus perubahan bahasa di bawah.
  Jangan upload zip v1 lagi.
- Seluruh tampilan situs di luar Kalkulator kini berbahasa Inggris: judul "Notes of a
  Mediocre Engineer", hero, tab "Carousel Archive", pencarian, urutan (Newest/Oldest/Title A–Z),
  filter kategori (mis. Career & Campus, Heat & Mass Transfer, Chemical Engineering Fundamentals),
  tanggal format en-US, empty state, "Load 24 more", About, dan footer.
- **Yang TIDAK berubah bahasanya:** judul dan isi caption postingan Instagram (konten asli,
  tetap Indonesia) dan **seluruh tab Kalkulator** — 9 kalkulator, label, tombol, hasil, dan
  catatan tetap berbahasa Indonesia, termasuk format angka koma desimal.
- Terverifikasi end-to-end di browser uji (32 cek UI + 64 cek kalkulator dari v1):
  arsip 250 postingan tetap dirender, filter per kategori dan pencarian jalan
  (mis. filter Career & Campus = 27 postingan, search "heat" ketemu),
  tab Arsip/Kalkulator berpindah dengan benar, dan KO Drum tetap menghitung D = 650 mm.

## Kalkulator 8: Flare KO Drum + Kalkulator 9: Separator Vertikal (2026-11-21, v1)
Dari file `Flare_KO_Drum_Calculation__1.xlsx` dan `Vertical_Separator_Template_v1.xlsx`
yang Alvin kirim 21 Nov 2026. Keduanya basis GPSA Engineering Data Book 14th Ed. Sec. 7
(Souders–Brown), mode DESIGN + RATING.

**#8 Flare KO Drum (horizontal):** K York/GPSA (ft/s → m/s), Vmax Souders–Brown,
luas uap minimum di HHLL, pencarian DESIGN diameter terkecil (kelipatan 50 mm, 300–3000 mm)
yang lolos S-B dan kriteria settling droplet (Vt: Stokes / Intermediate / Newton dari K1),
nozzle (batas momentum inlet 1500/2250 half-open, vapour outlet 3750, liquid 1 m/s),
volume level (segmen silinder + kedua head) dan waktu tinggal antar level + sump check.
**#9 Separator Vertikal (2 fasa):** K York/GPSA + faktor service (Glycol/Amine 0,6;
Compressor 0,7; Vacuum K = 0,2 ft/s) + demister (tanpa demister K × 0,5), diameter dari
luas uap (dibulatkan ke 25 mm), tinggi holdup tiap pita level dari waktu tinggal
(NLL di tengah pita LLL–HLL), T/T minimum dan L/D, nozzle (inlet half-open 3750,
vapour outlet 5400, liquid 1 m/s; tinggi nozzle inlet = ND × 25,4 mm).

## Verifikasi (21 Nov 2026, dihitung independen dari rumus file)
- **KO Drum, contoh file** (P 901,108 kPa(g); uap 1481 kg/jam, ρ 7,664; cairan 0,321 kg/jam,
  ρ 963; μ 0,23 cP; HHLL 500 mm; target L/D 3): K = 0,09616 m/s · Vmax = 0,9662 m/s ·
  luas min 0,05556 m² · **D = 650 mm, L = 1950 mm, L/D = 3,0** · fill 0,8254 ·
  luas aktual 0,05793 m² · v uap 0,9266 m/s · K1 = 27,11 (Intermediate) ·
  Vt = 0,09237 m/s · v maks basis Vt = 1,0444 m/s — **semua sama persis dengan file**,
  termasuk pencarian DESIGN (D = 650 mm pertama yang lolos) dan nozzle
  (min ID 2,487 / 2,188 / 0,0135 inch; ND 16/8/2″ → OK).
- **Separator Vertikal, CASE 1** (P 1000 kPa(g); uap 10000 kg/jam, ρ 20; cairan 1500 kg/jam,
  ρ 736): K = 0,09550 m/s · Vmax = 0,5142 m/s · luas 0,2701 m² · D perlu 586,4 mm →
  **D = 600 mm, CSA 0,2827 m², v = 0,4912 m/s, V/Vmax = 0,955** · tinggi min
  150/181/181/150/241 mm vs specified 150/200/200/150/250 (semua OK) ·
  **T/T min 2302,4 mm → T/T = 2350 mm, L/D = 3,92** · nozzle min ID 4,638/4,084/1,057 inch
  (ND 6/6/2″ → ρv² 1339/1159, OK) — **semua sama persis dengan file.**

## Temuan cross-check (ditulis juga di panel kalkulatornya)
1. **Viskositas KO Drum 0,23 cP** tampaknya viskositas cairan, bukan uap — dipakai untuk Vt
   droplet (fase kontinu uap). Kalau pakai viskositas uap (~0,015 cP), Vt naik ~8×
   (0,092 → 0,746 m/s, rezim Newton), tapi **diameter hasil desain tetap 650 mm**
   karena Souders–Brown yang menentukan. Kalkulator memakai 0,23 cP apa adanya dari file
   (bisa diubah) dan mencatat ini.
2. **Rumus volume head elipsoidal di file KO Drum** (πD³/12·(3x²−2x³)) lebih kecil dari
   rumus baku geometri — di level rendah hanya ~15% dari volume 2 head yang benar.
   Dampaknya kecil karena yang dipakai selisih antar level (~13% di waktu tinggal) dan
   waktu tinggal contoh memang sudah sangat besar (laju cairan hanya 0,321 kg/jam →
   ~22.000 menit). Kalkulator memakai rumus baku dan mencatat selisihnya.
3. **Batas momentum nozzle beda antara kedua file** (KO Drum: inlet 2250 / vapour 3750;
   Vertikal: inlet 3750 / vapour 5400). Masing-masing kalkulator memakai batas dari
   filenya sendiri — konfirmasi ke spek proyek bila ragu.
4. Waktu tinggal KO Drum ~11.000–25.000 menit (8–17 hari) karena laju cairan sangat kecil —
   sump check lolos dengan margin besar; itu aritmetika yang benar, bukan error.

## Perubahan 2026-11-28 (v5): font Canva, cover foto pabrik, arsip 255 postingan
- **Font halaman awal diganti ke font Canva Alvin**: judul Source Sans 3 Black (900),
  isi Open Sans — dimuat dari Google Fonts. Kalkulator tetap Aptos (tidak berubah).
  Tidak ada lagi IBM Plex Sans Condensed di situs ini.
- **Cover hero sekarang pakai foto pabrik**: menara kilang dari bawah (low angle) di
  dalam kartu "255+ notes", dengan gradasi gelap di bawah supaya judul putih tetap
  terbaca; lingkaran kuning dan aksen lain dipertahankan. Foto: Dheeraj Singh, Pexels
  (lisensi gratis) — file `assets/cover-pabrik.jpg`, kredit ditulis di bawah kartu.
- **Arsip diperbarui ke 28 November 2026: 250 → 255 postingan** (5 postingan baru
  sejak 2 Oktober, semua bukan reels): Steam & Boiler (24 Nov), FPSO (10 Nov),
  Reaksi Berantai & Thermal Runaway (31 Okt), Process Engineering Short Course
  (25 Okt, masuk Event Posters), Pohon: Pabrik dengan CAPEX Paling Murah (23 Okt).
  Kategori baru: energi 25→27, safety 18→19, acara 11→12, fundamental 98→99.
  Total akun @che_magz saat ini 335 postingan, 16.876 followers.
- **Teks di bawah "Carousel archive" kini Bahasa Indonesia**: "Cari topik di seluruh
  arsip atau pilih kategorinya. Setiap kartu langsung menuju postingan Instagram
  aslinya." UI lainnya tetap Inggris, Kalkulator tetap Indonesia.
- Verifikasi: 50 cek UI + 64 cek kalkulator lolos di jsdom (test-en-ui.js,
  test-9calc.js); kedua blok script lolos node --check; judul kartu tetap putih
  Source Sans 3 900 di atas gradasi (cek computed style).

## Perubahan 2026-11-29 (v6): cover buku Chem-Verse + judul Indonesia (revisi docx Alvin)
- **Cover hero diganti ke cover buku "Into the Chem-Verse"** (desain Alvin sendiri,
  kuning + siluet kilang + stick figure berhelm) — file `assets/cover-chemverse.png`
  (466×629, dari Book_cover.png). Foto kilang Pexels + kredit Dheeraj Singh sudah
  tidak dipakai. Kartu hero sekarang tampil bersih tanpa teks overlay (cover-nya
  sudah punya judul sendiri di tengah) dan rasionya 4/5 → 3/4 supaya cover tampil
  utuh (crop hanya ~1% atas-bawah). Kredit di bawah kartu: "Cover: Into the
  Chem-Verse · @che_magz". Ring kuning + gradasi gelap di kartu dihapus.
- **Judul jadi Bahasa Indonesia**: `<title>` + H1 = "Catatan Engineer Medioker"
  (kata "Medioker" tetap diberi highlight kuning), tagline hero = kalimat Alvin
  verbatim: "Temukan topik tulisan Instagram @che_magz di sini…."
- Arsip, kategori, dan Kalkulator tidak berubah (masih 255 postingan, 12 Event
  Posters masih ada — lihat poin 3 revisi, masih menunggu keputusan Alvin).
- Verifikasi: 53 cek UI + 64 cek kalkulator lolos di jsdom (test-en-ui.js
  diperbarui ke v6); kedua blok script lolos node --check; computed style
  mengonfirmasi H1 Source Sans 3 900 + Open Sans + Kalkulator Aptos.

## Perubahan 2026-11-29 (v6.1): header arsip Bahasa Indonesia
- Klarifikasi Alvin: bukan arsipnya yang dihapus — header section arsip diganti
  Bahasa Indonesia: "Carousel archive" → **"Cari Arsip"** (H2 saja; tab
  "Carousel Archive" tetap sebagai navigasi). Arsip tetap 255 postingan,
  Event Posters tetap ada (penghapusannya masih menunggu keputusan Alvin).
- Verifikasi: 53 cek UI + 64 cek kalkulator lolos di jsdom; node --check OK.

## Perubahan 2026-11-29 (v6.2): cover di-embed ke dalam HTML (perbaiki gambar broken)
- Bukti dari screenshot Alvin: halaman + font ke-load, tapi gambar cover tampil
  broken (alt text kelihatan, kotaknya kosong) — karena `index.html` dibuka
  sendirian tanpa folder `assets/` di sebelahnya (mis. dibuka langsung dari
  dalam zip). File gambarnya sendiri tidak rusak.
- Perbaikan: cover buku "Into the Chem-Verse" sekarang di-embed sebagai data
  URI (base64, PNG di-re-encode bersih 105.055 byte) langsung di dalam
  `index.html` — gambar tampil walau HTML dibuka sendirian, tanpa bergantung
  pada file eksternal. File `assets/cover-chemverse.png` dan
  `assets/cover-pabrik.jpg` yang sudah tidak terpakai dihapus; `assets/` kini
  hanya berisi `placeholder.jpg`. `index.html` 494 KB, tetap jauh di bawah
  batas 25 MB per file GitHub.
- Verifikasi: 54 cek UI + 64 cek kalkulator lolos di jsdom (termasuk cek data
  URI ter-decode jadi PNG valid dan pikselnya identik dengan Book_cover.png);
  node --check OK.
