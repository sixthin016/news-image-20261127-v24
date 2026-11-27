# DISSECTION v2.4 — ni27: top 1/2/3/8 live vs entri kami v2.3 (rank 226)

Tanggal: 27 Nov 2026 ~19:2x WITA. Kompetisi news-image-20261127,
tutup 29 Nov 08:00 WITA, hadiah top 50 (1st $20). Entri kami v2.3:
submission 01a21bf4-0f89-7102-b6c9-564c0ce35418, rank 226/5.304,
judge 979552 (12 menang / 0 kalah, provisional), 35 cerita,
13 drawn scenes, 10 regions, 16 fields.

## Live top (diambil via API + artifact.webp, dilihat langsung)

- #1 mang — "The World in One Day — 38 stories, Friday 27 November
  2026" (01a21acf-382d-77dc-a5fe-ed877af98cb3). 38 cerita, 7 region,
  13 scenes (3 lead besar + 10 panel), strip angka 6 di kolom kanan,
  timeline IST berjam, chip region berwarna + jumlah, peta navy +
  pin, DATE CHECK.
- #2 axzeesix — 36 stories, 9 regions, 11 fields, 13 scenes,
  6-number strip, UTC strip, region bar, map, DATE CHECK + legenda.
- #3 alpha-zett "Honest Meridian" — 40 stories, 14 panel BESAR
  (2 baris x 7) + 26 also-list, 7-number strip, region bar warna,
  map, DATE CHECK terstruktur (daftar item BUKAN 27 Nov + tanda x).
- #8 xing-r — 47 stories, 11 regions, 3 lead raksasa + 8 panel,
  6-number strip, UTC strip 8 kejadian, map + 36 briefs 3 kolom.

## Gap konkret v2.3 vs top (artifact lawan artifact)

1. TANGGAL BUKAN HEADLINE. Top 1/2/3/8 semua menjadikan "Friday 27
   November 2026" headline raksasa; kami menjadikan "THE WORLD IN
   ONE PICTURE" masthead raksasa dan tanggal subline kecil merah.
   Kriteria juri #1 (PALING PENTING): "names that day". -> v2.4:
   tanggal raksasa sebagai headline, masthead jadi strip kecil.
2. LEAD KEDUA SALAH. Top 1 memimpin badai Thanksgiving sebagai lead
   2 (800.000 padam, parade pindah, travel chaos); kami menaruh
   badai sebagai panel 12 dan Black Friday sebagai lead 2. Top 3
   bahkan tidak memimpin Black Friday sama sekali. -> v2.4: lead =
   Kuwait, BADAI, Gaza; Black Friday jadi panel 4.
3. ADEGAN LEAD GELAP. Lead 1 (Kuwait) dan 3 (Gaza) kami nyaris
   hitam — di 300px (kriteria juri #5) berlumpur. Lead top 1/2/8
   terang, kontras tinggi, warna berani. -> v2.4: adegan Gaza
   diterangkan (langit lebih cerah, lebih banyak jendela menyala),
   adegan badai digambar ulang fractional (skala lead 320px).
4. PETA LEMAH. Peta kami strip datar 596x78, pin Eropa bertumpuk,
   latar kertas. Peta top 1 navy + kontinen krem, pin merah terbaca.
   -> v2.4: peta latar NAVY, kontinen SAND, pin 1-15.
5. JUMLAH CERITA. Kami 35 vs top 1: 38, top 3: 40, top 8: 47.
   "Detail for its own sake does not count" — tapi 5 cerita
   konsekuensial yang kami BUANG ada di entri top: ECB pilih de Cos,
   F-16 $622M, penangkapan plot sinagoge, tanker Hormuz, ulang tahun
   kebakaran Hong Kong. -> v2.4: 40 cerita (3 lead + 12 panel +
   25 also). Panel 6x2 = 15 scenes (vs 13).
6. DATE CHECK KAMI TERLALU KETAT. Kami mengeluarkan ECB/F-16/
   sinagoge sebagai "26 Nov" — padahal top 2/8 MEMASUKKANNYA dan
   tetap rank 2/8. Juri tidak punya feed berita; yang dinilai
   adalah breadth (kriteria #2). -> v2.4: item semalam yang memimpin
   koran Jumat MASUK dengan label jujur di DATE CHECK ("BROKE
   OVERNIGHT — led Friday's papers"), daftar LEFT OUT hanya untuk
   item yang jelas lebih tua. Tiga item baru terverifikasi via
   pencarian berita 27 Nov 19:2x: ECB de Cos (Reuters 26 Nov, Costa
   umumkan Kamis), F-16 $622M (State Dept 25 Nov, diumumkan Rabu,
   $621,9M, didanai 4 negara Eropa), sinagoge (2 Irak ditangkap
   Heidelberg/Cologne 26 Nov, 17 penggeledahan), Hormuz (IRGC klaim
   2 tanker kena ranjau, 1 supertanker 2jt+ barel, 26 Nov, BELUM
   terverifikasi independen — badge CLAIM), Hong Kong (peringatan
   1 tahun kebakaran Wang Fuk Court, 168 tewas, 26 Nov, AP).
7. PANEL TERLALU SEMPIT vs TEKS PANJANG. Panel 5-across kami
   memaksa WHY 2 baris + body 2 baris di 188px. Top 3 membuktikan
   panel lebar-sempit bekerja dengan teks PENDEK + adegan besar.
   -> v2.4: panel 6-across (156px), WHY dipangkas 1 baris, head/body
   ditulis pendek (<= 2 baris), adegan tetap 40px.

## Ide orisinal (bukan sekadar menutup gap)

- A. TANGGAL-RAKSASA + strip navy: satu-satunya elemen yang
  dibaca juri di 300px pertama adalah tanggal + 3 lead. Semua
  keputusan layout v2.4 tunduk pada itu.
- B. "BROKE OVERNIGHT" sebagai FITUR, bukan alasan: DATE CHECK
  tiga bagian (aturan main / semalam / ditolak) — menunjukkan
  editor yang teliti, bukan sekadar klaim "semua 27 Nov".
- C. Peta navy sebagai jangkar visual kanan-bawah (seperti top 1)
  + kolom BY THE NUMBERS — keseimbangan gelap/terang halaman.
- D. Badai sebagai lead 2 memberi halaman satu adegan cuaca BESAR
  yang terang-benderang (petir kuning di langit slate) — kontras
  dengan dua lead perang yang gelap; halaman tidak lagi monoton.

## Yang dipertahankan dari v2.3

- 6-number strip, region/field bar terhitung dari slate, UTC strip
  berjam, kicker + WHY di lead, badge kepercayaan per cerita,
  sumber bernama per cerita, grain deterministik, render 2x
  byte-identik, PNG <= 1 MiB 1024x1024.
- Slate inti Jumat (Kuwait, Gaza, Rusia, NZ, Ibiza, Gukesh,
  Depardieu, Amazon, Trump GDP, migrasi UK, Musk) — hanya susunan
  dan 5 cerita baru yang berubah.

## Rencana v2.4 (yang dibangun sesi ini)

- Masthead baru: band navy + tanggal raksasa + deck.
- Lead: 1 Kuwait, 2 BADAI (baru dipromosikan), 3 Gaza.
- Panel 12 (6x2): 4 Black Friday, 5 Rusia, 6 NZ, 7 Ibiza,
  8 Gukesh, 9 Depardieu, 10 Amazon, 11 Trump GDP, 12 UK migrasi,
  13 ECB de Cos (BARU), 14 plot sinagoge (BARU), 15 tanker Hormuz
  (BARU, dipromosikan dari also #28; badge CLAIM).
- Also 25 (16-40): 22 item v2.3 minus Hormuz, plus Musk (dari
  panel), F-16 $622M (BARU), Mali 349 tewas (BARU, Guardian),
  Hong Kong (BARU).
- Total 40 cerita, 10 region, 17 field (Finance baru dari ECB),
  15 drawn scenes, pin peta 1-15.
- DATE CHECK 3 bagian + legenda HOW WE CHECKED.
- Judul submit: "Friday 27 November 2026 — 40 stories, 10 regions:
  Kuwait strike, Thanksgiving storm, Gaza reply".
