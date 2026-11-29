# Tontonan Meta Ads Library — Kauniyah
**Tanggal riset:** 29 November 2026 · **Disusun oleh:** Muse Laptop (lanjutan pekerjaan yang terhenti karena timeout cron; ekstraksi JSON tidak diulang dari nol)
**Bahan:** `work/ads-{avoskin,scarlett,somethinc,glad2glow,facetology,emina}.json` (2.163 iklan), `work/imgs/` (20 file = 16 gambar unik), `work/vids/som-241204a.mp4` + `som-241204a-45s.mp4`, `work/watch-som-241204a.json`
**Tugas asal (Muse Cloud, bridge.md 11:53 + 11:57 WIB):** tonton 5–10 video kompetitor paling lama tayang + 5–10 gambar statis paling lama tayang, cek iklan Kauniyah sendiri, dan beri satu rekomendasi hook untuk iterasi Ad 1 / Ad 2 di evaluasi hari ke-3 (Rabu 2 Des 2026).

## Ringkasan

- **Video tertua yang benar-benar ditonton sebagai file mp4: 1 iklan (Somethinc Calm Down Micellar Water, 4 Des 2024) dalam 2 versi** — 34 detik (split-screen demo) dan 45 detik (GRWM "Summer Makeup look"). Keduanya **tanpa voiceover**: audionya hanya lagu (K-pop di versi 34 dtk, lagu pop Inggris di versi 45 dtk), hook-nya murni visual + teks layar. Ini temuan terpenting: di kategori ini hook 3 detik pertama **tidak bergantung pada suara**.
- **Video lain (9 sisanya di tabel) tidak sempat ditonton sebagai video** — hook-nya diambil dari teks/copy iklan di JSON, dan ditandai `dari copy, belum ditonton`. Alasannya di bagian Batasan.
- **Gambar statis: 16 gambar unik dibaca langsung, semuanya bersih/informatif — TIDAK ADA format meme/humor di lantai tertua.** Yang paling dekat dengan humor hanya permainan kata di satu iklan Glad2Glow ("Pawang Hujan ✗, PAWANG MINYAK ✓") — itupun tetap iklan produk yang rapi, bukan meme.
- **Pola pemenang yang berulang:** (1) masalah kulit dulu, ingredient kemudian; (2) bukti visual before-after / klaim angka persen; (3) badge harga/diskon gaya Shopee; (4) CTA Shop Now → Shopee untuk mass market, Learn more → Instagram untuk premium.
- **Iklan Kauniyah sendiri BELUM TERVERIFIKASI tampil/terputar** — fetch publik ke Ads Library ditolak (HTTP 403); butuh browser live (lihat bagian Cek Kauniyah).
- **Rekomendasi hook:** pola *misdirection* Avoskin — "Kirain… ternyata…" — diadaptasi untuk Reneseed (lihat bagian Rekomendasi).

---

## A. Video — 10 iklan paling lama tayang

"Terlama" = tanggal mulai tayang tertua di data hasil ekstraksi 29 Nov 2026. Hanya baris 1 yang benar-benar ditonton; baris 2–10 hook-nya dari teks iklan (copy) di JSON.

| # | Brand — mulai tayang | Durasi | Hook 3 detik pertama (kata persis) | Format | CTA + landing |
|---|---|---|---|---|---|
| 1 | **Somethinc** — 4 Des 2024 (lib 1313588163330020) ✅ ditonton | 0:34 | Teks layar besar: **"HAPUS JEJAK"** + subtitle: *"hapus jejak pake Calm Down Gentle Micellar Water!??"* | UGC demo split-screen: kiri perempuan mengusap makeup, kanan panel produk + "VOUCHER s/d 50%". Tanpa voiceover, musik K-pop. | Learn more → Shopee (Beautyhaul / Somethinc Official Shop) |
| 1b | **Somethinc** — 4 Des 2024 (lib yang sama, versi ke-2) ✅ ditonton | 0:45 | Teks layar: **"Summer Makeup – look –"** 🌞🏖️🌴, close-up talking head | UGC GRWM / talking head: tutorial makeup, oles skintint ke wajah. Tanpa voiceover, lagu pop Inggris. | Learn more → Shopee |
| 2 | **Somethinc** — 4 Des 2024 (lib 924444455950411) | 0:30 | *"Kenangan boleh nempel di hati, tapi jejak makeup di kulit? No way!"* | UGC demo (dari copy) — varian ke-2 kampanye Micellar Water yang sama | Learn more → Shopee |
| 3 | **Somethinc** — 11 Des 2024 (lib 607750894939263) | 0:29 | *"Siap-siap, jejak makeup dan polusi akan hilang tanpa sisa!"* | UGC demo (dari copy) — varian ke-3 kampanye yang sama | Learn more → Shopee |
| 4 | **Somethinc** — 18 Des 2024 (lib 1673910376806151) | 0:24 | *"RACUN BARU! Click, Swipe, Plumpy Lips with Ceraplump Tinted Lip Balm SPF 25 PA++++"* | Demo bibir (dari copy) — "racun" = bahasa gaul "wajib beli" | Learn more → Shopee |
| 5 | **Somethinc** — 8 Jan 2025 (lib 1293394111811179) | 0:21 | *"🚨 SOS SUNBURN 🚨 — Kulit merah, perih & kering gara-gara sunburn? 😱"* | Problem-alarm + demo produk Calm Down Skinpair R-Cover Cream (dari copy) | Learn more → Shopee |
| 6 | **Somethinc** — 9 Jan 2025 (lib 1105556354370781) | 0:45 | *"Approved ✅ Hapus Jejak biar Glow Up✨ — Bersihin muka se-effortless itu"* | UGC demo + social proof (dari copy) | Learn more → Shopee |
| 7 | **Avoskin** — 12 Jun 2026 (lib 856811240358566) | 0:24 | *"Kirain glowing… ternyata wajah lagi produksi minyak berlebih 😭"* | UGC talking head (dari copy) — Miraculous Retinol Ampoule | Learn more → Instagram |
| 8 | **Facetology** — 11 Des 2025 (lib 1519466382436206) | 0:15 | *(tidak ada teks/copy sama sekali — video murni visual)* | Video produk pendek (dari durasi + CTA) | Shop now → Shopee |
| 9 | **Scarlett** — 14 Sep 2026 (lib 1201972815485089) | 0:15 | *"Tone up-nya tahan lama, cocok dipakai aktivitas! … tanpa whitecast, no graycast, dan tahan 6 jam!"* | Demo produk Daily Tone Up Cream (dari copy) | Shop now → Facebook |
| 10 | **Glad2Glow** — 8 Jul 2026 (lib 36800458086236297, KOL elisarynii) | 0:37 | *"Lagi mager makeup tapi tetap pengen kelihatan fresh? 🤍✨"* | UGC kreator, Tone Up Cream (dari copy) | Shop now → Shopee |

**Catatan video:**
- Somethinc mendominasi lantai tertua: 6 dari 10 video tertua adalah Somethinc, dan iklan Micellar Water-nya tayang sejak **4 Des 2024 — hampir 12 bulan** saat riset ini dibuat. Satu Library ID bisa menyajikan **beberapa versi video berbeda** (terbukti: lib 1313588163330020 mengembalikan versi 34 dtk di satu pengecekan dan versi 45 dtk di pengecekan lain).
- Video tertua per brand (halaman resmi): Avoskin 12 Jun 2026, Scarlett 14 Sep 2026, Glad2Glow 15 Sep 2026 (halaman resmi; versi KOL lebih tua, 8 Jul 2026), Facetology 11 Des 2025, Emina 31 Okt 2026 (kedelapan video resmi Emina bertanggal sama — kemungkinan satu batch unggahan).
- Transkripsi Somethinc 34 dtk: Whisper small (bahasa Indonesia, VAD) menghasilkan **0 segmen ucapan**; tanpa VAD terdeteksi lirik lagu Korea — artinya **tidak ada narasi suara sama sekali**. Transkrip tersimpan di `work/vids/som-241204a-transcript.json` (dengan catatan ini).

---

## B. Gambar statis — 10 iklan paling lama tayang

Semua gambar di bawah **dibaca langsung dari file-nya** (bukan dari metadata). "Mulai tayang" = tanggal di JSON. 20 file di `imgs/` = 16 gambar unik (duplikat: som-250630b = som-250630c; fac-260813 = fac-260815; sca-260914c = sca-260914d; avo-261110a = avo-261110b).

| # | Brand — mulai tayang | Teks DI gambar (kata persis) | Layout | Nada | Kenapa awet (satu kalimat) |
|---|---|---|---|---|---|
| 1 | **Somethinc** — 30 Jun 2025 (lib 1752055519081707) | "CLINICALLY PROVEN / FULL PATHWAYS OF BRIGHTENING SKIN SPECTRUM — Mencerahkan kulit & memudarkan tampilan noda gelap" + "GLUTABRIGHT™ & COLLAGEN / FERULIC ACID / 12% VITAMIN C" + "BEFORE / AFTER" | Produk besar di kiri, headline kanan, kotak heksagon ingredient + 2 foto before-after | Bersih / informatif, nuansa lab-sains | Satu gambar menjawab "apa kandungannya, apa buktinya" tanpa perlu membaca caption. |
| 2 | **Somethinc** — 30 Jun 2025 (lib 3966038840392635) | "Clinically Proven, Science-Based Ingredients / SMOOTH SKIN SURFACE & DIAMOND LIKE GLOW / WITH DIAMOND MOLECULE / 96% Saw Brighter & More Luminous Skin*" | Model menyentuh pipi di kiri, serum besar di kanan, peralatan lab di latar | Bersih / premium | Klaim angka 96% + wajah model = bukti + aspirasi dalam satu tatapan. |
| 3 | **Somethinc** — 14 Jul 2025 (lib 2591291734596462) | "CLINICALLY PROVEN FOR SMOOTH & RENEWED SKIN / SKIN BOOSTER ★★★★★ / MULTI-LEVEL EXFOLIATION / 96% Setuju Komedo Berkurang*" | Serum kiri, 3 foto close-up kulit kanan berlabel "KOMEDO HITAM / KOMEDO PUTIH / KULIT KUSAM" | Bersih / klinis | Foto masalah kulit yang diperbesar bikin orang yang punya masalah itu langsung berhenti scroll. |
| 4 | **Somethinc** — 21 Jul 2025 (lib 24595666793350154) | "Clinically Proven, Science-Based Ingredients / MENCERAHKAN & MENYAMARKAN TAMPILAN BEKAS JERAWAT UNTUK KULIT SENSITIF" + badge "DISCOUNT UP TO 50%" + tombol "GET IT NOW" | Produk besar kiri, headline kanan, badge diskon besar di bawah | Bersih / promo | Headline masalah + diskon 50% + tombol beli = seluruh keputusan ada di gambar. |
| 5 | **Somethinc** — 17 Sep 2025 (lib 1693626487969674) | "KOMEDO BERSIH TUNTAS / Pakai Advanced Peeling Serum" + badge "WITH 20% MULTI-ACIDS EXFOLIANTS" | Produk kiri, 3 baris foto BEFORE/AFTER (pipi, hidung, pipi) di kanan | Bersih / bukti klinis | Tiga bukti before-after sekaligus — lebih meyakinkan daripada satu foto. |
| 6 | **Somethinc** — 22 Jun 2026 (lib, dari img-picks som-260622) | "✓ APPROVED BY THOUSANDS / TRY THE NEW FOREVER STAY EYELINER / 10K+ SOLD" + 2 tangkapan ulasan Shopee bintang 5 | Headline + angka penjualan besar, 2 kartu ulasan pembeli di bawah, produk kanan | Bersih / social proof | "10K+ sold" + ulasan asli pembeli = bukti sosial yang tidak perlu dipercaya dari brand-nya sendiri. |
| 7 | **Facetology** — 13 Agt 2026 (lib 1707996493808265) | "NEW! MICELLAR WATER+ / UNTUK SETIAP KEBUTUHAN KULIT" + "Acne & Cleanse — Kulit Berjerawat & Berminyak" vs "Hydrate & Cleanse — Semua Jenis Kulit" + "IMPROVED FORMULA" + "WITH LOCK-SAFE MECHANISM" | 4 botol sejajar, dibagi 2 kelompok masalah kulit | Bersih / edukatif | Satu gambar menjelaskan seluruh lini — pembeli langsung tahu varian mana untuk kulitnya. |
| 8 | ★ **Scarlett** — 14 Sep 2026 (lib 2275441599906827) | "CERAHNYA KELIHATAN, TAHANNYA SEHARIAN" + "FOR ALL SKIN TYPES — Normal / Oily / Dry" + gelembung "ALPHA ARBUTIN / INSTANT TONE UP! / NIACINAMIDE" + label harga "20 RIBUAN AJA!" + "CUMA HARI INI PROMONYA — GRAB IT FAST!" | Headline raksasa pink di atas, tube produk tengah, panel swatch 3 jenis kulit, label harga miring | Bersih / promo gaya Shopee | **Formula paling lengkap dan paling gampang ditiru: janji hasil besar + bukti cocok semua jenis kulit + harga murah + urgensi hari ini.** |
| 9 | **Glad2Glow** — 8 Nov 2026 (lib 1773021537101259) | "Pawang Hujan ✗ / PAWANG MINYAK ✓" + "Flawless Look / Awet Seharian" + badge "NEW LAUNCH! 35K" | Foto before-after close-up (berminyak vs matte) di tengah, produk kiri bawah | **Ringan / humor permainan kata** — satu-satunya nada lucu di 16 gambar | Satu-satunya yang memakai candaan — "pawang minyak" mengubah keluhan (minyak berlebih) jadi lelucon yang diingat. |
| 10 | **Emina** — 31 Okt 2026 (lib 2603187780182793) | "Kulit Plumpy, Halus, dan Cerah Merata!" + badge "Special Price 45K →" | Satu jar pink di atas buku catatan (flat-lay lifestyle), headline besar di atas | Bersih / ceria | Harga 45K sebesar headline — pembeli tahu ini murah sebelum membaca apa pun. |

### ★ Yang paling layak ditiru Kauniyah untuk Ad 3: **No. 8 — Scarlett Daily Tone Up Cream (14 Sep 2026)**

Alasan: formulanya bisa dipindahkan 1:1 ke produk Kauniyah Natural (Reneseed) tanpa mengubah gaya brand — headline janji hasil yang besar, panel bukti "cocok untuk semua jenis kulit", badge harga, dan strip urgensi. Draf adaptasinya: headline **"KULIT KENCANG, GLOWINGNYA KELIHATAN"**, panel bukti "BPOM • Halal • Dermatologically Tested", badge harga **"Mulai Rp75rb"**, strip bawah "CUMA HARI INI PROMONYA". Yang TIDAK ditiru: klaim "tahan 6 jam" (tidak relevan untuk skincare) dan harga 20 ribuan (di luar posisi harga Kauniyah).

### Gambar lain yang dibaca (6 unik sisanya, ringkas)
- **som-250630b/c** = gambar No. 2 (duplikat). **fac-260815** = No. 7 (duplikat). **sca-260914c/d** — "SKINCARE ROUTINE / BARRIER KUAT, KULIT SEHAT & GLOWING MENYELURUH", lineup 5 produk, bersih. **sca-260914b** — "3IN1 MULTI-ACNE CARE / LAWAN JERAWAT, RAWAT SKIN BARRIER & MENCERAHKAN", toner + 3 gelembung ingredient + badge Brand of the Year & Halal, bersih. **sca-260914e** — "Size 15ml RETINOL SERUM / Solusi kulit halus maksimal!", satu botol kecil + badge Brand of the Year, minimalis. **avo-261110a/b** — "Paket Skincare Glowing & Moist Combo" (YSB Lactic Acid + YSB Marine Collagen 30 ml), foto di tunggul kayu, nuansa botanis premium, harga hanya di CTA (Rp239.000). **emi-261031a** — "GLOW EMERGENCY SOLUTION / Apapun Masalah Kulit Kusam-mu Brighteningnya Emina", menu 3 produk dengan manfaat per masalah kulit, bersih/ceria. **g2g-261108a** — "POWDER ANDALAN DRY SKIN / Ada Size Baru!", wajah hijab split before-after + daftar 4 shade + badge "NEW! 20g 39K", gaya Shopee.

### Verifikasi soal meme/humor
**Tidak ada format meme/humor di lantai tertua (16 gambar unik).** Tidak ada template meme, gambar reaksi, atau caption lelucon. Satu-satunya unsur humor adalah permainan kata di G2G No. 9 ("Pawang Hujan ✗ / PAWANG MINYAK ✓") dan — di sisi video — copy Somethinc "RACUN BARU!" dan "Kenangan boleh nempel di hati, tapi jejak makeup di kulit? No way!". Artinya: di segmen skincare, yang bertahan lama adalah **iklan bersih + bukti**, bukan meme. Meme mungkin ada di iklan yang lebih baru/pendek umur, tetapi tidak terlihat di 20 gambar tertua yang diunduh — jadi jangan jadikan meme sebagai format utama Ad 3; maksimal selipkan satu permainan kata ringan seperti G2G.

---

## C. Cek iklan Kauniyah di Ads Library

**Status: BELUM TERVERIFIKASI — butuh browser live.**

- Pencarian web "Kauniyah Ads Library" tidak menemukan hasil Ads Library (hanya artikel review/blog Kauniyah Oil).
- Fetch langsung ke halaman Ads Library untuk kata kunci "Kauniyah" **ditolak server (HTTP 403 — access denied)** oleh fetch teks; tidak bisa diulang lewat jalur yang sama.
- Yang diketahui dari sisi lain: campaign Reneseed **sedang berjalan** (info bridge: cek berikutnya 15:11 WIB 29 Nov 2026; angka terakhir yang dicatat Muse Cloud: Rp5.867, 0 WhatsAppClick). Jadi iklan Kauniyah Natural ada di Ads Manager — tetapi **belum bisa dipastikan dari sesi ini apakah tampil normal dan terputar normal di Ads Library**.
- **Yang perlu dilakukan (oleh parent / browser live):** buka Ads Library di Chrome laptop via CDP seperti ekstraksi sebelumnya (atau browser utama), cari "Kauniyah" / halaman Kauniyah Natural, buka satu iklan, dan catat: apakah kartu muncul, apakah video terputar (currentTime bergerak), dan tanggal mulai tayangnya. Jangan ulangi fetch teks — sudah terbukti diblokir.

---

## D. Rekomendasi — satu hook untuk iterasi Ad 1 / Ad 2 (evaluasi 2 Des 2026)

**Hook yang diadaptasi: pola *misdirection* Avoskin (video No. 7, 12 Jun 2026, masih aktif 29 Nov 2026).**

- **Asli Avoskin:** *"Kirain glowing… ternyata wajah lagi produksi minyak berlebih 😭"*
- **Adaptasi untuk Reneseed (Ad 1 / Ad 2):** *"Kirain skincare lokal itu gitu-gitu aja… ternyata ada yang pakai biji tanaman endemik Indonesia. Namanya Reneseed."* — teks layar besar di 0–3 detik, talent berbicara santai ke kamera (UGC), lalu lanjut ke isi S-1 yang sudah ada.
- **Kenapa ini, bukan yang lain:**
  1. Strukturnya "kirain X, ternyata Y" — membalik ekspektasi penonton dalam 3 detik, pola yang sama dipakai Avoskin di video tertuanya yang masih jalan.
  2. Cocok dengan hook S-1 yang sudah ditulis ("Skincare lokal ini pakai biji tanaman endemik Indonesia") — hanya menambah bingkai *reveal*, isi video tidak perlu diubah.
  3. Lebih aman daripada meniru "HAPUS JEJAK" Somethinc (terikat produk pembersih) atau "SOS SUNBURN" (terikat masalah spesifik); pola Avoskin adalah pola *kalimat*, bukan pola produk.
- **Cara mengujinya di evaluasi 2 Des:** jadikan ini varian hook Ad 1 (isi dan CTA tetap), bandingkan dengan hook Ad 1 yang sekarang; yang dinilai hanya **tahan tonton >3 detik / CTR** — matikan yang kalah, buat 2 varian baru dari yang menang dengan mengganti 3 detik pertama saja (pola kompetitor).
- **Catatan:** copy persis Ad 1 / Ad 2 yang sedang tayang tidak ada di workspace ini (hanya konsep S-1 di `konsep-script-iklan-semua-produk.md`), jadi rekomendasi ini dipasangkan ke konsep S-1; bila hook live Ad 1/Ad 2 berbeda, terapkan pola yang sama ke hook tersebut.

---

## E. Batasan & metode

1. **"Terlama" = tertua di data yang terekstraksi, bukan tertua absolut.** Ekstraksi memakai scroll di Ads Library; hasilnya diurutkan Meta berdasarkan tayangan dan kedalaman scroll berbeda per brand (Avoskin 194 iklan, Emina 287, Facetology 148, Glad2Glow 599, Scarlett 684, Somethinc 251; total 2.163). Iklan yang lebih tua bisa saja tidak tertangkap.
2. **Noise pencarian kata kunci.** File JSON berisi iklan reseller, retail (Alfamart, Guardian), dan yang tidak relevan (contoh: 3 "video Scarlett tertua" ternyata iklan kursus Meta Ads dari halaman "1-on-1 Ads Private Coaching"). Tabel video memakai filter halaman resmi; catatan kaki di tiap brand sudah memperhitungkan ini.
3. **Hanya 1 iklan video yang benar-benar ditonton sebagai file.** Video mp4 lain tidak ada URL-nya di JSON (URL video hanya muncul saat membuka detail iklan di browser). Sesuai instruksi, tidak dilakukan ekstraksi ulang via CDP — itu ranah browser live / parent. Hook baris 2–10 di tabel video berasal dari teks iklan, bukan dari menonton, dan sudah ditandai.
4. **Transkripsi.** `transcribe.py` (faster-whisper small) gagal di Python sistem (modul tidak terpasang; PyAV 19 tidak cocok dengan `decode_audio` faster-whisper 1.2.1; jaringan HuggingFace diblokir proxy). Solusi: venv `~/.faceless-shorts/venv` + input array numpy + `HF_HUB_OFFLINE=1` (model small sudah ter-cache). Hasil: tidak ada ucapan di kedua versi video Somethinc — hook-nya visual.
5. **Gambar.** 20 file dibaca langsung; 4 pasang duplikat (gambar yang sama dipakai beberapa versi iklan). Teks di gambar dicatat dari pengamatan visual, bukan OCR otomatis.
6. **Kauniyah.** Tidak terverifikasi di sesi ini (403 + tidak ada hasil pencarian). Lihat bagian C.
7. **Tanggal & status aktif** mengacu pada ekstraksi 29 Nov 2026; iklan bisa sudah berhenti setelah tanggal itu.
