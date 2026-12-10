# ATURAN WAJIB BIKIN GAME BUAT KONTES — teks verbatim user (disimpan 2026-12-01 22:53 WIB dari chat utama; user menempel daftar yang sama dua kali, 22:50 dan 22:53 WIB)

ATURAN WAJIB BIKIN GAME BUAT KONTES (berlaku di semua kontes game, jangan dilanggar):

1. SATU KONSEP — iterasi terus, jangan ganti tema di tengah kontes.
2. ULTRA HD — art berlapis realistis, elemen hero TANPA flat fill, scene padat hidup, UI glossy gaya HD (depth, shadow, medali potret, angka gede gampang dibaca), screenshot harus nunjukin scene penuh dan kebaca di ukuran thumbnail.
3. Screenshot WAJIB ditunjukin ke user sebelum submit. Pengecualian cuma kalau cutoff ronde blind udah mepet dan user belum bales: submit buat nyelametin ronde, screenshot ditunjukin langsung sesudahnya.
4. Kriteria juri: gameplay tuntas jalan + SISTEM KELIHATAN + polish. Teardown pemenang rank 1 = patokan kualitas, BUKAN buat dicopy.
5. Disiplin slot: sweep rank entry live dulu sebelum mulai bangun; entry harus jalan sampai selesai di sandbox juri; urutan submit dari terlemah ke terkuat; sekali submit TIDAK bisa ditarik.
6. MODE GALAK — target rank 1, jangan pernah submit asal-asalan. Kalau entry nggak bisa credibly ngelawan rank 1, jangan bakar slot.
7. 3D ASLI di canvas — perspektif beneran, objek bervolume, lighting dan shadow, bukan 2D rata.
8. HIGH-POLY — model detail tinggi, permukaan lengkung mulus, geometri padat terutama di hero. Low-poly stylized DITOLAK.
9. Resolusi render internal dinamis sampai 4K, adaptif turun demi FPS (target 60 FPS). Realism pass: matahari + shadow konsisten, atmospheric perspective, color grading hangat + vignette, tekstur prosedural — tidak ada permukaan hero yang terbaca flat fill.
10. Musik latar WAJIB: loop dramatis original disintesis WebAudio di dalam game (tanpa lagu komersial).
11. MESIN = WebGL2 tulis tangan (depth buffer, lighting per-fragment, normal mulus, fog eksponensial). Fallback cuma asuransi: webgl2 → webgl → 2D. Canvas-2D painter DILARANG jadi mesin utama. Three.js boleh sebagai opsi (file minified-nya kecil, tidak otomatis gagal authorship).
12. SEMUA OBJEK WAJIB SUPER REALISTIS — hero, NPC, hewan, properti, bangunan, tumbuhan, kendaraan, TANPA pengecualian dan tidak ada objek "minor" yang bebas. Proporsi realistis (kalau user ngasih gambar referensi, TRACE proporsi terukurnya), material realistis (kulit terbaca kulit, metal hanya di objek yang memang metal — benda hidup tidak boleh terbaca plastik/metal/robot), shading kontinu mulus (tanpa garis facet), tekukan sendi natural di figur berengsel.
13. KEPADATAN FRAME / "BERAT" — (1) satu set-piece besar per scene (kota, armada, benteng — jangan latar kebanyakan kosong), (2) banyak KEJADIAN barengan kelihatan di tiap frame yang dinilai (tempur, ledakan, lalu lintas, kerumunan, cuaca — bukan pemandangan doang), (3) dressing naratif: karakter bernama dengan status line, feed koms/radio, objektif eksplisit — screenshot harus terbaca sebagai momen dalam cerita, bukan sandbox. Build yang terbaca "sepi" GAGAL QC walau realistis.
14. SISTEM KELIHATAN & GAME TERASA GEDE (pola kiencx — SQUALL LINE menang final 91,05%, 42 menang 0 kalah, gambar bergaya lukisan menang karena kepadatan sistem, bukan realisme):
   - HUD di SEMUA tepi frame, semuanya sistem beneran: atas = objektif + timer/kondisi + teks syarat MENANG/KALAH eksplisit; satu sisi = checklist misi bertanda centang + peta/status hidup; sisi lain = panel sumber daya/kerusakan + kotak KEPUTUSAN atau status DENGAN konsekuensinya; bawah = klaster instrumen/status + strip kontrol.
   - Semua angka HIDUP: penghitung X/Y buat tiap objektif dan kolektibel, progress bar, callout kejadian ("+6000 ON SPEED"), multiplier combo.
   - Minimal satu karakter BERNAMA ngomong di dalam frame lewat garis koms/radio.
   - Struktur game harus GEDE: banyak stage/babak, progresi, upgrade/feats — dan JUDUL entry-nya sendiri mengiklankan volume isinya (contoh: "9 sorties, 18 stages, 3 storm fronts, 18 refits, 20 feats").
   - Screenshot gameplay tanpa HUD/sistem kelihatan = GAGAL QC walau realistis dan padat.

## Tambahan yang dikunci user pada 2026-12-01 (di luar daftar tempel di atas)
- 15. POLA PEMENANG JURI SCREENSHOT (08:50 WIB, ditegaskan 16:27 WIB) — palet terang hangat kebaca thumbnail; HUD tiap tepi berisi angka hidup; banner tengah = bacaan mekanik LIVE (bukan slogan); angka wajib berlabel akibat; strip skala wajib tampil DI DALAM frame gameplay; layar judul = etalase sistem (kartu sistem bernama + angkanya + strip kontrol); panel perkamen krem teks gelap. Polish yang tak terlihat di screenshot tidak pernah didahulukan dari kepadatan sistem yang terlihat. DITAMBAH 22:59 WIB atas persetujuan user (poin Opus dari teardown GALEMARK yang sempat kelewat): satu konsep visual yang nempel di kepala mengalahkan realisme generik yang lebih bagus (contoh GALEMARK: lautnya = peta navigasi beneran) — tiap entry wajib punya SATU konsep visual khas yang langsung dikenali juri.
- 16. SEMUA OBJEK HARUS SINKRON (15:47 WIB) — satu grade untuk semua elemen, dinilai sebagai satu frame utuh; putaran terakhir sebelum submit = sinkronisasi + QC frame utuh.
- 17. STANDAR REALISME = FRAME STORM BLACKTIDE ATAU LEBIH (16:37 WIB) — lantai minimum semua kontes game visual berikutnya.
- 18. TULISAN HARUS SESUAI FAKTA GAMEPLAY — JANGAN JUAL TULISAN (didiktekan 2026-12-01 22:47–22:48 WIB dengan nomor ASLI 19 dari user sendiri, DIKUNCI; DIRENUMBER menjadi 18 atas perintah user 2026-12-05 00:26 WIB — lihat addendum renumber di bawah) — setiap teks/angka/klaim skala dihitung dari sistem/data yang beneran ada di game; dilarang angka pajangan/inflasi.
- (Slot 18 yang lama: tidak pernah didiktekan user dan bertahun-tahun dijaga kosong; kekosongannya DITUTUP oleh renumber 2026-12-05 00:26 WIB — bukan dengan mengarang isi baru.)


---

## ADDENDUM 2026-12-02 (user directive, GALEMARK benchmark)

User's words (2026-12-02 14:43 WIB, after sending a live GALEMARK screenshot from his phone): "jadiin acuan bro buat kontes game lainya dari airnya reakistis dia oerahunya maju sendiri jadi kaya hidup beneran gamenya"

Meaning locked in: for ALL future game contests, GALEMARK is the reference for (1) realistic water, (2) the main object moving forward on its own (autonomous motion), (3) the game feeling truly alive. Recorded in ~/MEMORY.md (Commitments) and ~/workspace/makefun/builder-playbook.md.

Addendum to the addendum (2026-12-02 14:44 WIB): "minimap juga jalan beneran sinkron" — the minimap/chart must really work and stay in sync with the game world (drawn from live state). Recorded as point 4 of the GALEMARK benchmark in MEMORY.md + builder-playbook.md.


## ADDENDUM 2026-12-02 15:05 WIB (user rule: map mandatory + controls alive)

User's words: "jadiin aturan bro kalo di gamenya harus ada peat ya di bikin terus tombol yg buat mainin juga harus ada harus hidup" ("peat" = peta/map).

Locked meaning: (1) EVERY game must have a map/minimap/overview, always built — live and synced from real world state (for one-screen worlds, a live state-plan). (2) The buttons/controls for playing must be present in the frames AND alive — pressing them performs the real action; decorative buttons fail. Recorded in ~/MEMORY.md (Commitments) and the builder standard in ~/workspace/makefun/builder-playbook.md.


## ADDENDUM 2026-12-02 18:35 WIB (user rule: MUSIC — natural instruments, synced to the game)

User's words (2026-12-02 18:34–18:35 WIB, after playing Marigold Hollow on his phone): "musicnya kaya game mariobros jelek bgt bro gua pengen musik yg natural suaranya jangan gitu kaya perkusi bro" + "instrumen gtu lah tapi sinkron di gamenya" + "jadikan aturan gua ya bro".

Locked meaning (user did not assign a number; rule 18 stays EMPTY — do not renumber): (1) Game music must sound like NATURAL INSTRUMENTS — acoustic instrument voices (guitar, flute, soft pad), never chiptune/square-wave blips and never percussive pluck loops ("kaya perkusi" = fail). (2) The music must be SYNCED TO THE GAME — adaptive layers driven by real game state (day phase, weather, actions), crossfading with the game's life, not a detached loop. (3) Action SFX organic (rustle, thud, wooden clink), never arcade chirps. Applies to ALL game builds from now on. Recorded in ~/MEMORY.md and as check 6 in ~/workspace/makefun/builder-playbook.md.


## ADDENDUM 2026-12-02 19:19 WIB (user rule: SHOT SET MUST SHOW WEATHER + DAY PHASES — the living world in the screenshots)

User's words (2026-12-02 19:19 WIB, after finding RAIN text with no rain in his Marigold Hollow play): "tambhin juga pas di shot yg bagoan hujanya bro trs tambahin juga pagi siang sore malam nya biar lebih hidup catat bro jadiin aturan gua"

Locked meaning (user did not assign a number; rule 18 stays EMPTY — do not renumber): (1) The JUDGED SCREENSHOT SET must include a frame where the game's WEATHER is visibly happening (rain actually falling on screen — weather as text/banner only = FAIL, the defect he caught). (2) The shot set must show the DAY PHASES — pagi/siang/sore/malam (dawn/day/dusk/night) light visibly changing across frames, so the judge sees the world lives through a day, not one frozen sunny noon. (3) Weather and phase frames must be staged from REAL game state (genuine weather roll, genuine energy/time phase), never painted on. Applies to ALL game builds with weather/day cycles from now on. Recorded in ~/MEMORY.md and ~/workspace/makefun/builder-playbook.md.

Refinement (2026-12-02 19:59–20:01 WIB, user, while sending a Harvest Moon music video): "jagan cuma suara gitar yg kencang tapi semua instrumen musik nyatu kaya harvesmoon ini" then "kalo bisa mh jangan ada suara gitar tapi musik insturmen yg indah bersemangat buat ngebun gtu bro". Locked for Marigold Hollow: NO guitar voice in the music — the ensemble is piano + flute + strings/music-box warmth, beautiful and SPIRITED (bersemangat) for gardening; all instruments blended, none dominant. (General music rule unchanged for other games; this is his ear's verdict for this title.)


## ADDENDUM 2026-12-02 20:02 WIB (user rule refinement: MUSIC — NO GUITAR, BEAUTIFUL + SPIRITED, ALL BLENDED)

User's words (2026-12-02 19:59–20:02 WIB, sending a Harvest Moon music video): "jagan cuma suara gitar yg kencang tapi semua instrumen musik nyatu kaya harvesmoon ini" → "kalo bisa mh jangan ada suara gitar tapi musik insturmen yg indah bersemangat buat ngebun gtu bro" → confirmed as a rule: "ya catat di aturan gua".

Locked meaning (refines the 18:35 music rule; no number assigned, rule 18 stays EMPTY): (1) NO guitar voice in the game's music — the reference ensemble is piano + flute + warm strings + music-box sparkle + soft bass, Harvest Moon style. (2) The music must be INDAH + BERSEMANGAT — beautiful and spirited/energising to work to, not sleepy. (3) ALL instruments BLEND into one texture — no single instrument dominant or sticking out. Recorded in ~/MEMORY.md and builder-playbook.md check 6.

## Addendum 2026-12-02 21:46 WIB — ketukan perkusi lembut + matahari per jam (dari playtest HP pass 13 Marigold Hollow)
- User (verbatim intinya): "musiknya tinggal tambahin ketukan kaya perkusi gtu bro" — musik game ditambah lapisan KETUKAN perkusi LEMBUT ALAMI (shaker, hand-drum lembut, ketukan kayu) di bawah melodi, terkunci ke grid tempo, menyatu pelan (tidak dominan), adaptif terhadap fase/cuaca. Ini REFINEMEN aturan musik: yang dilarang tetap lead petik kotak ala Mario Bros/chiptune; ritme lembut alami justru DIMINTA.
- User: "pagi gk terbit matahari siangnya jga trs sore sama juga kaya datar aja cuma beda gelap gua pengenya ada matahari yg tiap jam menginari sesuai hari itu" — SETIAP game bersiklus hari WAJIB punya MATAHARI YANG TERLIHAT JELAS bergerak per jam sesuai jam game asli: cakram matahari besar terbaca di thumbnail & layar HP, terbit timur → busur siang → terbenam barat; cahaya direksional mengikuti matahari (bayangan berayun & memanjang pagi/sore, pendek siang); temperatur warna per jam (emas fajar, putih siang, jingga senja). Langit/cahaya yang cuma beda gelap-terang = GAGAL. Posisi matahari harus cocok dengan jam yang ditampilkan (aturan 19).

## Addendum 2026-12-02 21:50 WIB — rumah harus bisa dimasuki, ada sesi game di dalam (dari playtest HP Marigold Hollow)
- User (verbatim intinya): "itu kan ada rumah gua pengen orangnya persis kaya rumhnya dia bisa masuk bisa keluar trs ada sesi game pas di dalam rumahnya entah dia ambil benih atau tidur atau ambil air pas kita pencet tombol2 itu" — bila game punya rumah/home base: karakternya WAJIB bisa MASUK dan KELUAR rumahnya, dan di DALAM rumah ada sesi gameplay beneran yang terhubung ke tombol-tombol permainan yang sudah ada: ambil benih (dari peti/rak benih di dalam), tidur (di kasur di dalam → hari berikutnya), ambil air (di bak/sumur dalam rumah → isi ulang alat siram). Rumah yang cuma pajangan eksterior = GAGAL (turunan imersi Harvest Moon: pemain adalah orangnya, rumah itu rumah DIA).
- Penegasan user 21:52 WIB: "kita yg main juga bisa ngerasin sesi di dalam rumahnya gitu bro" — interior WAJIB ruang yang bisa DIHUNI pemain, bukan menu/cutscene: Poppy jalan bebas di dalam, pemain mendatangi perabotnya sendiri; ambience interior terasa (cahaya lampu hangat kontras cuaca/jam di luar, jendela menampilkan cahaya & cuaca asli di luar, suara hujan di luar terdengar samar dari dalam, anjing ikut masuk & tidur di dalam pas malam, jam game tetap berjalan di dalam).

## ATURAN RUMAH HIDUP — diformalkan user 2026-12-02 21:53 WIB ("jadiin aturan gua ya bro")
Aturan rumah di atas (addendum 21:50 + penegasan 21:52 WIB) kini ATURAN TETAP user, sejajar aturan musik & aturan shot hidup — user tidak memberi nomor (aturan 18 tetap KOSONG, jangan direnumber). Berlaku SEMUA game berikutnya yang punya rumah/home base: (1) karakter bisa masuk-keluar rumahnya; (2) di dalam ada sesi gameplay beneran terhubung tombol permainan (ambil benih, tidur, ambil air/isi ulang alat); (3) interior adalah ruang huni yang bisa dirasakan pemain — jalan bebas di dalam, ambience hidup (lampu, jendela cuaca/jam asli, suara luar samar, penghuni lain ikut masuk), jam tetap berjalan. Rumah pajangan = GAGAL.

## ATURAN UI 3D + NOTIF KECIL TRANSPARAN — diformalkan user 2026-12-02 21:57 WIB ("jadii aturan gua bro")
Dari masukan 21:56 WIB ("itu kotak tulisan tulisanya di bikin 3d bro tulis yg notfnya di bikin agak kecil transparan"), kini ATURAN TETAP user — tanpa nomor (aturan 18 tetap KOSONG). Berlaku semua game berikutnya: (1) tulisan & kotak panel HUD/banner/tombol dibikin 3D — huruf timbul (emboss/bevel + bayangan lembut), panel berasa punya kedalaman, BUKAN flat; (2) teks notifikasi/speech karakter dibikin LEBIH KECIL dengan panel SEMI-TRANSPARAN supaya tidak menutupi pemandangan/scene di belakangnya.

## Addendum 2026-12-02 21:57 WIB — musik ada sesinya per fase hari (refinemen aturan musik)
- User: "musiknya jagan itu itu aja jadi ada sesinya bro pagi siang sore malam" — musik game TIDAK BOLEH satu loop yang sama seharian: WAJIB ada SESI musik berbeda per fase hari dari jam game asli — PAGI (cerah, penuh harap), SIANG (paling penuh & bersemangat, ketukan terkuat), SORE (hangat, lebih lembut), MALAM (sepi, music box + strings lembut, tanpa ketukan) — tiap sesi melodi/harmoninya sendiri (keluarga nada yang sama biar nyambung), ensemble aturan musik yang sama (tanpa gitar), crossfade antar sesi, dan variasi internal supaya tidak terasa loop pendek yang diulang persis.

## ADDENDUM — 2026-12-02 23:17 WIB (playtest HP, perintah user): SETIAP TOMBOL = REAKSI NYATA PETANI
User: "gua pengen pas kalo tiap tombol itu ada reaksi nyata dari si petaninya." Setiap tombol permainan yang ditekan WAJIB membuat karakternya terlihat melakukan aksinya di dunia (menabur = membungkuk + tangan ke tanah; menyiram = angkat gembor + menuang; tangan = mencabut/memungut; jual = mengangkat keranjang; tidur = jalan masuk rumah ke kasur). Angka HUD berubah saja = GAGAL. Aksi yang tidak bisa dilakukan (gembor kosong, benih habis, belum ada yang matang) WAJIB memicu reaksi jelas (geleng kepala/mengangkat bahu + omongan jujur menyebut alasannya) — tombol mati tanpa respons = GAGAL. Berlaku semua game berikutnya.

## ADDENDUM — 2026-12-03 01:26–01:36 WIB (playtest HP Marigold Hollow, perintah user): MATAHARI BERSINAR + LANGIT MALAM (bulan & bintang)
User (2026-12-03 01:26 WIB, lihat screenshot HP-nya sendiri): "itu apa bro kaya telor ceplok" — matahari yang intinya pucat dikelilingi cincin oranye tebal bertepi keras TERBACA SEBAGAI TELOR CEPLOK = GAGAL. Refinemen cek cakram matahari (banked 2026-12-02 23:12): (1) INTI matahari WAJIB dominan (≥ ±55–60% diameter cakram terlihat); (2) korona = gradasi cahaya LEMBUT yang menyebar ke langit, TANPA cincin keras dan TANPA pita oranye jenuh yang seragam; warna oranye/merah jam rendah hidup DI INTI dan memudar keluar, bukan donat di sekeliling pusat pucat; (3) uji wajib di framing COMPACT (HP) — lolos desktop saja tidak cukup.
User (2026-12-03 01:34–01:35 WIB): "sekalian aja matahari tuh ada sinarnya nyorot gtu bro" → "yg realistis bro" — matahari WAJIB BERSINAR MENYOROT: berkas sinar cahaya memancar dari cakram, REALISTIS/fotografis ala sinar matahari asli menembus kabut (crepuscular), jatuh cahayanya lembut dan alami, paling panjang/terasa di jam rendah (pagi & sore), lebih pendek/lembut siang. Sinar kaku geometris ala gambar anak / spike kartun = GAGAL; kalau sebuah berkas terbaca sebagai bentuk gambar tempelan, lembutkan sampai terbaca sebagai CAHAYA.
User (2026-12-03 01:35 WIB): "shot nya ada yg sesi maoam juga gua pengen lihat bulan nya tambahin bintang kecil di langit yg biru" — LANGIT MALAM di shot malam yang dinilai WAJIB menampilkan: (1) BULAN sebagai cakram berbentuk jelas dan tidak mungkin terlewat (kelihatan juga di thumbnail 320px & framing HP): ada bercak maria/tekstur permukaan lembut (bukan lingkaran putih polos), tepi (limb) tegas, halo lembut menyebar ke langit; (2) BINTANG-BINTANG KECIL betebaran di langit biru malam: titik-titik mungil dengan terang & ukuran BERVARIASI (sedikit yang terang, kebanyakan redup), sebaran acak alami (bukan grid, bukan confetti seragam), tidak di bawah garis cakrawala. Berlaku semua game berikutnya yang punya siklus siang–malam. User tidak memberi nomor — aturan 18 tetap KOSONG, jangan direnumber.

## ADDENDUM — 2026-12-03 13:07 WIB (kegagalan Marigold Hollow, perintah user "catat jangan sampe keulang, terapin di aturan gua"): BATAS GAMBAR SUBMISSION ≠ SET REVIEW + GERBANG EKSEKUSI
Fakta kegagalan: submission Marigold Hollow (best-gardening-game-20261201-2200) FAILED total — "execution 1: the program exited with code 1", tidak pernah dinilai, tanpa skor/rank/hadiah. Penyebab terbukti via reproduksi persis: folder screenshots/ berisi 8 gambar padahal caps buildDossier maksimum 4 → program menolak menulis dossier → exit 1. Kit check lolos 14/0 karena check TIDAK PERNAH mengeksekusi main.ts.
Penegasan user (2026-12-03 13:07 WIB): "kirim ke gua mh bebas mau 20 gambar juga" — set screenshot yang dikirim KE USER buat review BEBAS jumlahnya; yang dibatasi adalah ISI FOLDER SUBMISSION.
Aturan tetap (tanpa nomor — aturan 18 tetap KOSONG), berlaku semua kontes game berikutnya:
(1) Folder screenshots/ di dalam submission WAJIB berisi TEPAT 4 gambar — maksimum yang diizinkan make.fun untuk keluarga kit game ini (perintah user 2026-12-03 13:09 WIB: "jangan kirim 3 kirim 4 aja maximalnya di makefun"); jangan pernah kurang dari 4. Tiap gambar ≤256 KiB, sisi panjang ≤1280px, sisi pendek ≥480px. Set review yang dikirim ke user terpisah dan bebas jumlahnya — JANGAN PERNAH mencampur set review ke folder submission.
(2) GERBANG EKSEKUSI WAJIB sebelum submit: jalankan main.ts entry di pohon final yang akan di-submit DUA KALI (MAKEFUN_OUTPUT_DIR ke dua folder berbeda) — keduanya WAJIB exit 0 dan outputnya byte-identik (diff -r bersih). Kit check TIDAK menggantikan gerbang ini. Gagal satu saja = JANGAN submit, perbaiki dulu.
(3) Empat frame yang masuk submission dipilih sebagai yang terbaik dari set review dan tetap wajib membuktikan dunia hidup (aturan shot hidup): cover hero + aksi + cuaca terlihat + fase hari — dibuktikan dalam 4 frame, bukan ditambah framenya.

## ADDENDUM — 2026-12-03 14:35 WIB (dari review user atas frame malam Tidecrest Harbour GP, perintah user "catat bro tambahin ke aturan gua"): LAMPU MALAM WAJIB NYALA + API TURBO/NOS DI MOBIL BALAP
User (verbatim): "kalo malam harusnya lampu lampu nyala bro trs mobilnya racing ada api trubo dan nos".
Aturan tetap (tanpa nomor — aturan 18 tetap KOSONG), berlaku semua game berikutnya:
(1) ADEGAN MALAM WAJIB ADA LAMPU YANG NYALA: lampu yang ada di dunia game (tiang lampu sirkuit/jalan, floodlight, lampu bangunan) harus terlihat NYALA beneran pas malam — ada cahayanya (glow/kerucut cahaya) dan jatuhnya kelihatan di permukaan (aspal/tanah/bangunan). Malam yang cuma digelapin tanpa satu pun lampu nyala = GAGAL.
(2) GAME BALAP: mobil WAJIB punya API TURBO/NOS — api knalpot (jet api biru-oranye, inti panas, lidah api bergerigi — bukan blob cahaya bulat) yang keluar pas boost/turbo aktif. Api WAJIB terikat ke sistem boost asli game (aturan 19): api cuma boleh tampil di frame yang state boost-nya beneran aktif dan meter boost di HUD konsisten dengan itu — api tempelan tanpa sistem = GAGAL.

## ADDENDUM — 2026-12-03 15:13 WIB (perintah user sesudah playtest HP Neon City GP, "lu harus bisa nyesuain sama gamenya kalo tiap kontes game catay itu" [catat itu]): GAYA WAJIB MENYESUAIKAN GENRE GAME
Aturan tetap (tanpa nomor — aturan 18 tetap KOSONG), berlaku semua kontes game berikutnya:
Musik dan gaya presentasi WAJIB menyesuaikan genre/tema game-nya — TIDAK ada satu gaya pakem buat semua game. Contoh yang user putuskan langsung: game BALAP = musik ROCK yang nantang adrenalin (gitar distorsi, drum ngegas, tempo cepat) — aturan musik instrumen natural ala Harvest Moon (tanpa gitar) HANYA berlaku buat game kalem sejenis farming/simulasi santai, BUKAN buat semua game. Sebelum bangun game apa pun, tentukan dulu gaya yang cocok sama genre-nya (musik, palet, tempo, rasa), baru bangun. Memaksakan gaya satu game ke game lain yang genrenya beda = GAGAL.

## ADDENDUM — 2026-12-03 23:26 WIB (perintah user dari screenshot rival Apex Horizon + Sunset GP, "tulisan transparannya nonjol gitu sama minimapnya juga gtu" + "terapin juga di semua kontes game biar cakep gitu bro"): PANEL KACA GELAP + TULISAN NONJOL
Aturan tetap (tanpa nomor — aturan 18 tetap KOSONG), berlaku SEMUA kontes game berikutnya:
(1) Panel/HUD/kotak teks WAJIB bergaya KACA GELAP transparan: latar gelap tembus pandang + blur, teks putih terang menyala, satu keluarga aksen neon yang konsisten. Tulisan WAJIB NONJOL — tetap kebaca jelas di thumbnail ±320px bahkan di atas area scene paling terang (cahaya lampu, langit, pantulan). Panel terang model krem/perkamen transparan = GAGAL: tulisannya tenggelam di area terang (cacat persis yang user tangkap di Neon City GP, 2026-12-03 23:24 WIB — transparan saja TIDAK cukup, harus transparan DAN nonjol).
(2) Minimap ikut bahasa yang sama: panel kaca gelap; outline trek/tempat digambar TEBAL MENYALA warna aksen; penanda hero terang dan cukup besar buat kebaca di thumbnail; grid latar sangat samar atau dihilangkan — peta harus kebaca sebagai gambar menyala dari tempatnya, BUKAN grid/tabel. Data peta tetap hidup dari state dunia asli (aturan peta wajib tetap berlaku penuh).

## ADDENDUM — 2026-12-04 00:09 WIB (perintah user, "makanya lu kalo ngasih judul harus sesuai sama gamenya dong catat itu"): JUDUL WAJIB SESUAI ISI GAME
Aturan tetap (tanpa nomor — aturan 18 tetap KOSONG), berlaku semua kontes game berikutnya:
Judul/nama entry game WAJIB sesuai dengan isi game yang beneran ada — visual, tema, dan elemen yang ter-render di game. Dilarang memakai unsur nama yang tidak ada di game-nya. Kasus pemicu (2026-12-04 00:07 WIB): user menolak nama "NEON CITY GP" karena game-nya tidak punya unsur neon sama sekali, dan memerintahkan ganti balik ke nama awal game itu, TIDECREST HARBOUR GP. Judul ditentukan DARI isi game; kalau dunia/tema game berubah di tengah pembangunan, namanya WAJIB ikut berubah menyesuaikan — bukan sebaliknya.
Penegasan user 2026-12-04 00:10 WIB ("harus singkron kata gua juga"): judul juga WAJIB sinkron dengan kata/istilah user sendiri — bila user menyebut game dengan nama atau istilah tertentu, judul entry mengikuti kata user, bukan istilah karangan sendiri.

## ADDENDUM — 2026-12-04 00:29 WIB (perintah user, "lu terapin aturan gua harus sinkron harus realistis"): SINKRON VISUAL WAJIB
Aturan tetap (tanpa nomor — aturan 18 tetap KOSONG), berlaku semua kontes game: visual di setiap frame WAJIB sinkron dengan state yang frame itu sendiri nyatakan, dan realistis: lampu jalan hanya nyala saat fase malam/senja atau langit beneran gelap (badai = samar maksimal) — lampu nyala di siang cerah = GAGAL (user menangkap ini di TIDECREST HARBOUR GP 2026-12-04 00:28 WIB); api NOS WAJIB KELIHATAN tiap HUD/state bilang boost aktif — probe angka lolos tidak cukup kalau apinya ketutup efek lain (user menangkap ini 2026-12-04 00:25 WIB); benda langit sesuai fase; cuaca terlihat sesuai klaimnya; setiap sumber cahaya di frame wajib punya alasan yang konsisten sama fasenya. Pemeriksaan ini dilakukan dengan MATA di frame final — bukan cuma probe.
Penegasan user 2026-12-04 00:32 WIB ("realistis di semua game dan objeknya bro setara game ps2 lah"): lantai realisme untuk SEMUA game dan SEMUA objek = setara game PS2 — objek termodel dengan proporsi beneran, permukaan BERTEKSTUR (bukan flat fill polos), pencahayaan + bayangan yang masuk akal. Di bawah kelas itu = belum layak tayang.

## ADDENDUM — 2026-12-04 09:55 WIB (perintah user, "catat bro di aturan", sesudah hasil final racing diumumkan): LEMBAR SCREENSHOT = PRODUK YANG DINILAI
Konteks (fakta, 2026-12-04 06:34 WIB): TIDECREST HARBOUR GP — game lengkap, rapi, semua sistem jalan — finish rank 72 dari 6.684 entry dengan skor 69,86%, di luar zona bayar; rank 1 sage-tapir-37-2880 di 88,20%. Penjelasan bro yang user sahkan buat dicatat: "Juri gak mainin game-nya — dia cuma nilai dari lembar ini [contact sheet] + outline kode."
Aturan tetap (tanpa nomor — aturan 18 tetap KOSONG), berlaku semua kontes game berikutnya:
(1) JURI TIDAK PERNAH MEMAINKAN GAME-NYA. Penilaian game = HANYA dari lembar contact sheet berisi 4 screenshot (dibandingkan berpasangan lawan lembar entry lain) + outline sumber. Jadi 4 frame itu BUKAN dokumentasi — 4 frame itu PRODUKNYA di mata penilai.
(2) Keempat frame WAJIB disusun sebagai IKLAN game: paling nendang di pandangan pertama DAN kebaca di ukuran thumbnail — tiap frame langsung kebaca (game apa, lagi ngapain, sistem apa yang jalan), padat momen terkuat game-nya (aksi puncak, efek paling spektakuler, HUD paling hidup). Frame yang "bagus/cukup" = kalah; buktinya Tidecrest: lengkap dan rapi tetap cuma 69,86%.
(3) Daftar bidikan (shot list) ditentukan SEJAK AWAL pembangunan, bukan sesudah game jadi: bangun game supaya momen-momen paling menjual itu beneran ada dan bisa ditangkap. QC terakhir dilakukan pada LEMBAR RAKITAN (contact sheet 2×2) sebagai satu gambar utuh — itu artefak persis yang dinilai — bukan cuma frame satu-satu.

---

## ADDENDUM — 2026-12-04 17:40 WIB (perintah user sesudah membandingkan lembar pemenang racing LITHO GRAND PRIX berdampingan dengan lembar TIDECREST HARBOUR GP kita: "panelnya kita kembaliin ke pola dia jelas tegas"): PANEL KEMBALI KE POLA PEMENANG — KREM TERANG, TEKS GELAP JELAS TEGAS

(1) Panel/HUD/kotak teks WAJIB mengikuti pola pemenang: panel KREM/PERKAMEN TERANG, teks GELAP TEBAL — JELAS dan TEGAS, kontras tinggi, kebaca di thumbnail ±320px. Addendum ini MENGGANTIKAN addendum kaca gelap 2026-12-03 23:26 untuk urusan panel — aturan kaca gelap DICABUT oleh user sendiri.
(2) Minimap ikut bahasa yang sama: panel terang, outline tempat digambar tebal dan jelas sebagai gambar tempatnya (bukan grid), penanda hero besar dan tegas. Data peta tetap hidup dari state dunia asli (aturan peta wajib tetap berlaku penuh).
(3) Aturan lain TIDAK berubah: aturan 1–19, lantai realisme PS2, dan sisa pola LITHO tetap berstatus tambahan referensi saja.

---

## ADDENDUM — 2026-12-04 17:59 WIB (perintah user: "terapin juga visual/grafiknya setara ps2" + "jadiin aturan gua"): ADOPSI POLA PEMENANG = KEPADATAN + STRUKTUR SAJA, GRAFIK TETAP SETARA PS2

(1) Setiap kali pola pemenang kontes diadopsi, yang diambil HANYA kepadatan isi + struktur penyajian (skala konten, mekanik bernama, susunan bab frame, judul lembar spesifikasi). Gaya visual pemenang TIDAK ikut diadopsi.
(2) Visual/grafik SEMUA game WAJIB tetap setara PS2: objek berproporsi beneran, permukaan bertekstur, cahaya + bayangan dinamis yang masuk akal — termasuk frame katalog/atlas dan frame peta. Gaya flat/poster = GAGAL, walau meniru pemenang.

---

## ADDENDUM — 2026-12-04 23:06 WIB (perintah user: "udh sip bro catat buat aturan gua gabungin sama yg lama" — sesudah perbaikan frame Atlas TIDECREST disahkan user): FRAME TIDAK BOLEH ADA RUANG KOSONG — PEMANDANGAN WAJIB PENUH & INDAH

Konteks: user menangkap frame Atlas (8 sirkuit) TIDECREST HARBOUR GP masih punya ruang kosong dan pemandangannya kurang indah (2026-12-04 18:32 WIB: "shot tiga yg 8 sirkuit masih ada kosong bro kurang indah pemandanganya"). Perbaikan — pelabuhan hidup mengelilingi meja atlas (gudang beratap, rumah bea cukai + menara jam, 3 crane dermaga, yard kontainer, kapal layar + kapal kontainer, perahu nelayan, pelampung kanal, dermaga kayu, mercusuar kedua di tanjung timur, awan + dua kawanan camar) — disahkan user 2026-12-04 23:06 WIB ("udh sip") dan diperintahkan jadi aturan tetap, digabung dengan aturan lama.
Aturan tetap (tanpa nomor — aturan 18 tetap KOSONG), berlaku semua kontes game berikutnya:
(1) TIDAK BOLEH ada ruang kosong besar di frame mana pun yang dinilai — air/langit/tanah kosong mengelilingi subjek utama = GAGAL, walau subjeknya sendiri bagus. Berlaku PALING KETAT di frame atlas/katalog dan frame peta, yang rawan jadi meja/diagram di tengah kehampaan. Aturan ini menggabung + memperkeras aturan lama "No flat voids" (permukaan besar wajib bertekstur) dan "Lembar screenshot = produk yang dinilai".
(2) Pemandangan pengisi WAJIB hidup dan indah: bangunan, kapal/kendaraan, kehidupan dunia (burung, orang, aktivitas), langit berbusana (awan, benda langit) — bertekstur, bercahaya, berbayang setara PS2; ditaruh di tepi frame, latar belakang, dan sekeliling subjek, TANPA menutupi subjek utama, angka-angkanya, dan panelnya.
(3) Pemeriksaan pakai MATA di frame final + lembar rakitan 2×2 + thumbnail ±320px: tanya "ada bidang kosong besar yang membosankan di frame ini?" — kalau ya, isi dulu sebelum lapor/submit.

---

## ADDENDUM — 2026-12-04 23:49 WIB (perintah user: "bro panelnya bisa seuakan sama yg di visual jadi nyatu bro" + "catat"): PANEL WAJIB MENYATU DENGAN VISUAL — SATU FRAME, SATU GRADE

Konteks: user meminta visual KESTREL DEEP SURVEY dibuat versi sinematik (2026-12-04 23:47 WIB), lalu memerintahkan panelnya disesuaikan dengan visualnya supaya menyatu, dan dicatat sebagai aturan.
Aturan tetap (tanpa nomor — aturan 18 tetap KOSONG), berlaku semua kontes game berikutnya:
(1) Panel/HUD/kotak teks WAJIB terasa menyatu dengan visual game-nya — satu frame, satu grade: rona/tint panel mengikuti grade visual scene-nya (termasuk grade sinematik bila game-nya sinematik), warna aksen panel diambil dari palet scene/dunia game-nya, dan cahaya/bayangan panel konsisten dengan cahaya frame-nya. Panel yang terbaca sebagai stiker UI asing yang ditempel di atas gambar = GAGAL.
(2) Identitas pola pemenang TETAP: krem/perkamen terang, teks gelap tebal, kontras tinggi, kebaca di thumbnail ±320px. Penyesuaian visual TIDAK BOLEH mengorbankan keterbacaan — menyatu dalam rona dan cahaya, bukan jadi transparan/gelap/ikut tenggelam ke scene.
(3) Pemeriksaan pakai MATA pada lembar rakitan + thumbnail: panel dan scene harus terbaca sebagai SATU gambar dengan satu grade, bukan dua benda dari dunia berbeda.

---

## ADDENDUM — 2026-12-04 23:55 WIB (perintah user: "jadiin pola dia buat gua" + "nah masukin ke aturan kontes game gua bro" — sesudah user menemukan entry CINDER ATLAS milik @kiencx di kontes luar angkasa yang sama): POLA KIENCX — SKALA SPESIFIKASI + TARUHAN DRAMATIS

Konteks (fakta): @kiencx = pemenang berulang (best-flight-game 91,05%; memimpin token-radar-01 96,68%). Entry luar angkasanya "CINDER ATLAS: 144 sites, 96 finds, 48 surfaces, 24 cutters, 24 modules, 12 wonders, 12 hazards. Every find is fuel: bring it home or burn it to get there." User memerintahkan polanya dijadikan aturan tetap kita. Sesuai aturan adopsi pola pemenang: yang diambil kepadatan + strukturnya; grafik tetap setara PS2; angka tetap WAJIB jujur (aturan 19) — jadi polanya mewajibkan MEMBANGUN skala aslinya, bukan menulis angka besar.
Aturan tetap (tanpa nomor — aturan 18 tetap KOSONG), berlaku semua kontes game berikutnya:
(1) JUDUL = LEMBAR SPESIFIKASI MULTI-KATEGORI: judul/deskripsi entry menyatakan hitungan BESAR dari BANYAK kategori isi sekaligus (situs, temuan, permukaan/biome, kendaraan/kapal, modul, keajaiban/wonders, bahaya/hazards, feats) — bukan satu angka. Semua hitungan dihitung dari data game yang beneran ada dan bisa dimainkan/dikunjungi; kategori yang diklaim wajib ada isinya.
(2) SKALA ISI DIBANGUN GEDE BENERAN: roster konten (tempat/situs/objek yang bisa dikunjungi) dibangun jauh melampaui kebutuhan minimum — puluhan sampai ratusan entri bernama yang tersebar di banyak kategori dan wilayah/sistem, supaya lembar spesifikasinya bisa bersaing dengan pagar juara (acuan: 144 situs kiencx). Roster pajangan yang tidak bisa dikunjungi/dimainkan = pelanggaran aturan 19.
(3) MEKANIK SATU KALIMAT YANG MENGUBAH HADIAH JADI KEPUTUSAN: mekanik khas dirumuskan satu kalimat tajam di mana sumber daya utama sekaligus biaya jalan (acuan kiencx: "every find is fuel — bring it home or burn it to get there") — setiap perolehan langsung menghadirkan pilihan pakai/simpan yang konsekuensinya nyata di sistem.
(4) GARIS TARUHAN DRAMATIS DI FRAME: HUD menampilkan pertarungan angka yang dihitung live dari sistem asli — yang dipegang pemain VS biaya mencapai tujuan/pulang; kekurangan tampil MERAH mencolok (acuan: "FUEL 31 · HOME COSTS 36 · SHORT 5"). Garis tujuan/pulang digambar di dunia/peta (rute putus-putus menuju rumah) supaya taruhannya terlihat, bukan cuma terbaca.
(5) KOTAK KEPUTUSAN BERKONSEKUENSI DI DALAM FRAME: minimal satu momen keputusan tampil di frame yang dinilai — dua pilihan bertombol ([T]/[R]) dengan konsekuensi konkret tertulis di masing-masing pilihan, semua nilai dari sistem asli.
(6) LOG HASIL BERITEM NILAI: panel log mencatat temuan/pencapaian per item dengan nilainya masing-masing (bukan cuma total), terlihat di frame konsekuensi/atlas.
Pemeriksaan: sebelum submit, cocokkan SETIAP angka di judul/frame dengan hitungan dari file data game (audit aturan 19); lembar rakitan wajib memuat garis taruhan + satu kotak keputusan + log beritem.

---

## ADDENDUM — 2026-12-05 00:11 WIB (penegasan user atas POLA KIENCX: "dia punya 144 site kita harus lebih dari dia pokoknya di setiap game polanya sama tapi kita naikan — kita harus di atas dia dari segi segalanya"): WAJIB DI ATAS PATOKAN — BUKAN MENYAMAI, MELAMPAUI

(1) Pola kiencx (addendum 2026-12-04 23:55) TIDAK untuk disamai — di SETIAP kontes game, angka spesifikasi entry kita WAJIB DI ATAS angka rival patokan teratas (hari ini kiencx; siapa pun pemegang pagar berikutnya) di SETIAP kategori yang sama: dia 144 situs → kita lebih dari 144; dia 96 finds → kita lebih; begitu juga surfaces, wonders, hazards, modul/feats, dan kategori lain yang tumpang tindih. Total skala juga di atas dia.
(2) Prosedur wajib sebelum bangun: sweep dulu angka spesifikasi entry rival teratas yang sudah live (judul/deskripsi + lembar screenshotnya), catat pagar per kategori, lalu tetapkan target kita = pagar + di atasnya, per kategori. Kategori yang tidak bisa dilampaui secara jujur TIDAK diklaim — kalahkan dia di total skala dan di semua kategori yang kita klaim.
(3) Semua angka tetap dihitung dari data game asli yang bisa dikunjungi/dimainkan (aturan 19 tidak berubah — yang dinaikkan SKALA BANGUNANNYA, bukan tulisannya). Audit hitung-ulang dari file data sebelum submit tetap wajib.
(4) Berlaku umum: "dia" = siapa pun rival patokan #1 di kontes itu, bukan cuma kiencx.

---

## ADDENDUM — 2026-12-05 00:13 WIB (perintah user: "dari visualnya juga dia bisa nyesuaikan di setiap game, gua mau lu gitu" — merujuk @kiencx): VISUAL WAJIB MENYESUAIKAN TIAP GAME

(1) Identitas visual WAJIB disesuaikan dengan game-nya, per kontes: palet warna, mood cahaya, bahasa aksen/typografi HUD, dan konsep visual khas dipilih DARI dunia + genre game itu sendiri — bukan satu gaya rumah yang ditempel ke semua game. Acuan: visual kiencx selalu terasa lahir dari game yang sedang dia masuki.
(2) Yang berubah per game: palet, temperatur/mood cahaya, aksen panel (selaras aturan panel menyatu), konsep visual khasnya, dan gaya presentasinya (selaras aturan kesesuaian genre untuk musik). Yang TIDAK berubah: lantai realisme setara PS2, pola panel krem teks gelap tegas yang kebaca thumbnail, kepadatan frame, tanpa ruang kosong, angka jujur (aturan 19).
(3) Uji: dua entry kita dari kontes berbeda TIDAK BOLEH terlihat seperti reskin satu sama lain — kalau lembar screenshot dua game bisa tertukar identitasnya, visualnya GAGAL menyesuaikan.

---

## ADDENDUM — 2026-12-05 00:15 WIB (penegasan user: "nah justru gua mau panelnya bisa disesuaikan di semua game"): PANEL JUGA MENYESUAIKAN TIAP GAME

(1) Desain panel BUKAN satu template tetap buat semua game — kulit panel (keluarga tint, aksen, perlakuan tepi/ornamen, rasa typografi, kesan materialnya) WAJIB disesuaikan dengan dunia + genre game-nya, sama seperti visualnya (perluasan addendum visual-menyesuaikan 2026-12-05 00:13 + panel-menyatu 2026-12-04 23:49). Contoh arah: panel game luar angkasa survei berasa kertas peta bintang/log ekspedisi; panel game balap berasa plat paddock; panel game farming berasa papan kayu/kertas buku cerita.
(2) Yang INVARIANT (lantai keterbacaan pola pemenang, tidak ikut berubah): panel terang, teks gelap tebal, kontras tinggi, kebaca di thumbnail ±320px. Yang beradaptasi adalah KULITNYA, bukan standar kebacanya.
(3) Uji: panel dua game berbeda harus terasa berasal dari dunia game masing-masing; panel yang bisa dipindah antar-game tanpa terasa asing = GAGAL menyesuaikan.

---

## ADDENDUM — 2026-12-05 00:15 WIB (koreksi user: "yg setara ps2 gk cuma lantai bro tapi semua objek atau visual"): SETARA PS2 ITU MENYELURUH — SEMUA OBJEK, SEMUA VISUAL

(1) Koreksi atas bunyi aturan 32/lantai realisme: "setara PS2" BUKAN sekadar lantai minimum untuk elemen penting — standar itu berlaku MENYELURUH: SETIAP objek dan SETIAP elemen visual di game (hero, properti kecil, dressing latar, pemandangan jauh, efek, benda langit, panel sekalipun) wajib setara PS2: berproporsi beneran, bertekstur, bercahaya + berbayang masuk akal.
(2) Tidak ada elemen yang boleh di bawah standar dengan alasan "minor", "cuma latar", atau "pengisi" — pengisi ruang kosong (aturan 38) pun wajib setara PS2, bukan bentuk sederhana asal nempel.
(3) QC: sapu frame per elemen — satu saja objek/visual di bawah kelas PS2 = frame belum lolos.

---

## ADDENDUM — 2026-12-05 00:26 WIB (perintah user: "Geser nomornya: 19 jadi 18, semua urut 1-43 tanpa kosong"): RENUMBER — TIDAK ADA LAGI SLOT KOSONG

(1) Penomoran set aturan DIGESER atas perintah user: aturan yang dulu bernomor 19 (TULISAN HARUS SESUAI FAKTA GAMEPLAY) menjadi nomor 18; seluruh addendum bernomor dalam kompilasi prompt (dulu 20–44) bergeser turun satu menjadi 19–43. Set lengkap sekarang URUT 1–43 TANPA nomor kosong.
(2) ISI TIDAK BERUBAH sama sekali — yang berubah hanya nomornya. Seluruh rujukan silang di dalam dokumen prompt sudah disesuaikan (mis. rujukan "aturan 19" lama = "aturan 18" baru; addendum A–Y dalam dokumen Inggris isinya sama, rujukannya ikut digeser).
(3) Riwayat tetap tercatat: nomor 19 asli adalah pemberian user sendiri (2026-12-01 22:47 WIB) dan slot 18 lama memang tidak pernah didiktekan — kekosongannya ditutup oleh pergeseran ini, BUKAN dengan mengarang aturan baru. File prompt terbaru: ~/workspace/makefun/game-contest-rules-FULL-ID-1-43.md (file 1-44 lama dihapus).

---

## ADDENDUM — 2026-12-05 00:58 WIB (perintah user: "gua mau lu terapin di semua kontes — catat", sesudah membedah panel CINDER ATLAS @kiencx dari screenshot): POLA PANEL SINKRON ALA KIENCX — BERLAKU SEMUA KONTES

(1) Panel/HUD utama BUKAN kotak tema besar yang ditempel di atas scene. Pola yang benar (dari frame utama kiencx): HUD = **strip tipis di tepi frame** dengan alas mengikuti warna/cahaya scene (mis. strip gelap navy transparan di game luar angkasa), tulisan emas/krem/cyan **langsung di atas scene**, angka kunci raksasa, aksen **merah solid khusus taruhan/kekurangan**.
(2) Label dunia — nama tempat, hasil scan, garis rute — **ngambang di scene itu sendiri**, warnanya dari palet scene; kotak keputusan cukup beralas gelap transparan tipis di tengah scene.
(3) Lembar terang/krem HANYA untuk frame lembar spesifikasi/atlas (tabel angka raksasa) — bukan kulit bawaan semua panel.
(4) Ini memperdalam aturan panel-menyatu + panel-menyesuaikan-tiap-game: kulit panel lahir dari dunia game-nya DAN cara nempelnya meniru pola sinkron ini. Uji gagal: panel terasa seperti stiker/kotak kertas yang bisa dipindah ke game lain tanpa terasa salah.
(5) Lantai keterbacaan tetap: kontras tinggi, kebaca ±320px, angka/sistem tetap asli (aturan 18). Berlaku untuk SEMUA kontes game berikutnya tanpa kecuali.

---

## ADDENDUM — 2026-12-05 11:46 WIB (perintah user: "fiturnya banyak bro kaya game yg tadi luar angkasa" + "kunci bro aturan yg barusan gua bilang"): FITUR GAME HARUS BANYAK

(1) Setiap entry game WAJIB membawa BANYAK fitur/mekanik gameplay yang beneran jalan — bukan satu mekanik tipis sendirian. Susunan acuan: mekanik inti (loop utama) + ekonomi sumber daya + satu sistem twist + keputusan berkonsekuensi + karakter bernama yang berbicara/narator + peta/minimap hidup + fase waktu/progresi (stage/malam/babak) + upgrade/feats + log hasil.
(2) Setiap fitur yang diklaim WAJIB beneran berfungsi di game (aturan 18) dan WAJIB KELIHATAN di frame yang dinilai (aturan 13/14). Game yang cuma punya satu mekanik tanpa lapisan sistem lain = GAGAL.
(3) Addendum ini menjadi aturan bernomor **45** dalam set lengkap (file prompt: game-contest-rules-FULL-ID-1-45.md; dokumen Inggris: addendum AA). Ia menegaskan jadi satu syarat eksplisit apa yang sebelumnya tersebar di aturan 13, 14, dan 39.

## Addendum 2026-12-05 19:10 WIB — ATURAN 46: FITUR DITAMBAH TERUS SAMPAI MENTOK (perintah user: "fitur di game harus bisa di tambah terus sampe mentok gk bisa tambah kalo masih bisa tambah aja terus")

(1) Fitur game TIDAK PERNAH dinyatakan "cukup" selama masih bisa ditambah. Setiap build WAJIB terus menambah fitur/mekanik yang beneran berfungsi (aturan 18) dan KELIHATAN di frame yang dinilai (aturan 13/14), sampai benar-benar MENTOK.
(2) "Mentok" = titik di mana tambahan berikutnya akan merusak salah satu gerbang (screenshot tepat 4, gerbang eksekusi 2x byte-identik, kit check), membuat lembar sesak/tidak kebaca di thumbnail, atau membahayakan deadline. Selama belum mentok, jawaban atas "masih bisa ditambah?" selalu: BISA — TAMBAH.
(3) Addendum ini menjadi aturan bernomor **46** dalam set lengkap (set kini 1–46; dokumen Inggris: addendum AB). Ia memperkeras aturan 45: bukan cuma "banyak", tapi "sebanyak yang muat dengan aman".

---

## Addendum 2026-12-07 11:29 + 12:12 WIB — ATURAN KARAKTER MANUSIA: HIGH-POLY SETARA PS2, TIDAK BOLEH KOTAK, HARUS SELESAI (perintah user: "catat bro aturan gua kalo orang harus setara ps2 gk boleh kotak high poly", lalu "orangnya juga blm bener bro gk sempurna" + "nah catat di aturan gua")

(1) Setiap karakter manusia di setiap entry game WAJIB dibangun **high-poly setara PS2**: proporsi manusia asli (±1/7,5 tinggi kepala), segmen padat, siluet halus — BUKAN figur dari kotak/silinder polos seragam yang kebaca manekin numpuk. Figur kotak = GAGAL.
(2) **Shading halus** (normal per-vertex) untuk bagian figur bila renderer mendukungnya — permukaan berpetak/faceted = belum selesai.
(3) **Muka harus ada dan kebaca pas di-zoom**: mata, alis, isyarat hidung/mulut; rambut bervolume (poni/sanggul/massa rambut), bukan tempelan tipis.
(4) **Detail baju selesai**: kerah/lapel, kancing mantel, sabuk + gesper, topi dengan tepian yang benar; tangan berbentuk sarung tangan beribu-jari, bukan balok.
(5) **Berdiri natural**: lengan menggantung dengan siku agak menekuk, bahu rileks — bukan tegak kaku kayak tiang.
(6) **Verifikasi WAJIB pakai crop zoom tiap figur** sebelum submit (bukan cuma frame lebar): figur yang di crop masih kebaca primitif/belum selesai = GAGAL. Berlaku untuk SEMUA orang di layar, termasuk NPC dan figur latar — tanpa pengecualian.
(7) Addendum ini memperdalam aturan karakter yang dicatat 2026-12-07 11:29 WIB dan tes primitif di builder-playbook; ia berlaku untuk semua build game berikutnya.

---

## Addendum 2026-12-07 16:04 WIB — ATURAN 47: FORMAT LEMBAR = POLA APART, KORANNYA JUARA 1 (perintah user: "tambahin ke aturan gua sekarang formatnya kya yg menang juara satu game ini polanya gtu")

(1) FORMAT lembar yang dinilai mengikuti pola juara 1 word game "APART" (@europa-nova, rank 1/11.993, 85,52%): SELURUH game disajikan sebagai SATU HALAMAN yang kebaca — masthead besar, mekanik tercetak, status terbaca sekilas. JURI ITU PEMBACA, BUKAN PEMAIN: dia tidak memainkan game-nya, dia MEMBACA lembarnya.
(2) Kalimat mekanik inti WAJIB SATU kalimat, tercetak besar di lembar (acuan APART: "THE LETTERS NEVER MOVE. ONLY THE SPACES DO."), dan mekanik itu WAJIB TERLIHAT MEMBAYAR di frame 1 — bukan cuma ditulis.
(3) Seluruh status game kebaca kayak halaman: strip penghitung yang selalu tampil, log beritem, angka kunci raksasa. TES APART: orang asing yang liat FRAME 1 doang WAJIB bisa nyebutin seluruh game-nya dalam SATU kalimat. Nggak bisa = lembar GAGAL, sebagus apa pun gamenya.
(4) Cerita/mood/dressing dunia TIDAK BOLEH menutupi game-nya. Bukti: WORDLIGHT VALE (mekanik ketutup cerita) final rank 11.295/11.993, $0 — sementara APART yang "cuma kirim koran" juara 1.
(5) Cakupan: genre halaman (kata/puzzle/kartu/board) pakai bentuk koran/halaman PENUH ala APART. Kontes dunia-3D tetap tunduk penuh pada aturan PS2/WebGL2/fitur (aturan 31/43/45/46 tidak berubah) — di sana pola APART berlaku sebagai HUKUM PENYAJIAN di atasnya: mekanik bernama tercetak di lembar + terlihat membayar di frame 1 + seluruh status kebaca sekilas.
(6) Addendum ini menjadi aturan bernomor **47** dalam set lengkap (set kini 1–47). Tes APART yang sama juga tercatat di builder-playbook.md sebagai gerbang QC lembar.

---

## Addendum 2026-12-07 16:27 WIB — ATURAN 48: SEMUA KONTES GAME IKUT POLA JUARA BALAP "LITHO" (perintah user: "menurut gua ya semua kontes game pola nya kaya yg juar game race itu bro")

(1) Pola juara best-racing-game "LITHO GRAND PRIX" (88,20%) menjadi TEMPLATE STRUKTUR bawaan untuk SEMUA kontes game berikutnya — bukan cuma kontes balap, bukan cuma pas genre-nya mirip.
(2) Isi polanya: (a) SATU mekanik bernama yang TERLIHAT MEMBAYAR di frame; (b) FRAME 1 = AKSI PUNCAK di tengah permainan, BUKAN menu/judul; (c) 4 frame = 4 BAB: aksi puncak → setup/grid → atlas/bukti skala → frame konsekuensi berisi hasil; (d) JUDUL = LEMBAR SPESIFIKASI angka multi-kategori; (e) angka kunci RAKSASA, teks kecil minim; (f) HUD strip tepi saja, scene tetap bersih; (g) sistem-sistem bernama yang SALING MENGUNCI; (h) struktur source ikut dinilai — file kecil, satu tugas, bernama jelas.
(3) Pola ini mengatur STRUKTUR PENYAJIAN. Ia duduk bersama aturan 47 (TES APART: mekanik tercetak + terlihat membayar di frame 1 + status kebaca sekilas) dan TIDAK mengubah lantai visual: grafik tetap setara PS2 menyeluruh (aturan 31/43), panel tetap pola 34/44, angka tetap jujur (aturan 18), fitur tetap banyak dan ditambah sampai mentok (aturan 45/46).
(4) Addendum ini menjadi aturan bernomor **48** dalam set lengkap (set kini 1–48). Teardown lengkap LITHO: ~/workspace/makefun/racing-teardown/TEARDOWN.md.
(5) Penegasan user 2026-12-07 16:30 WIB dari foto LITHO itu sendiri: "tulisanya gede gede bro trs karakter atau bendanya jelas" — dua sifat yang WAJIB ikut: (a) TULISAN GEDE-GEDE: semua tulisan yang dinilai di lembar dibuat besar dan langsung kebaca (bukan cuma angka kunci — judul, label, status, log semua dibaca juri dalam sekali lirik; teks mungil yang harus di-zoom = GAGAL); (b) KARAKTER ATAU BENDA JELAS: setiap karakter dan benda di frame kebaca jelas wujudnya — siluet tegas, detail kelihatan, tidak ada figur/benda yang kabur atau menyatu dengan latar; berlaku juga di ukuran thumbnail ±320px.

---

## Addendum 2026-12-07 20:53 WIB — ATURAN 49: POLA EUROPA-NOVA (perintah user: "terapin pola dia bro")

Dari bedah entry europa-nova (juara 1 word game "APART" 855.252, gardening "Jadewater" 898.304, survival "Seventh Tide" 888.877 — 3× juara 1 dalam 7 hari; 42 placed dari 53 entered; entry space "Wellrunner" dibedah frame-per-frame 2026-12-07):
(1) KOSTUM VISUAL GANTI TIAP GENRE — tidak ada satu gaya tetap: game kata = koran letterpress, game luar angkasa = kartun vektor datar cerah. Yang tetap adalah HUKUM KEBACA-nya, bukan kostumnya. Gaya tiap entry lahir dari genre + dunianya, dipilih buat MAKSIMAL kebaca: bentuk tegas, warna kontras kuat, terang/bersih, setiap benda langsung ketahuan wujudnya juga di thumbnail ±320px.
(2) JUDUL POLOS ala europa: judul = nama + subjudul genre ("Wellrunner: a space exploration game", "APART: word game") — TANPA angka spesifikasi dijejalkan ke judul. Angka-angka spesifikasi tetap wajib ada dan asli (aturan 18), tapi tempatnya di FRAME ATLAS/SPESIFIKASI dan di strip status, bukan di judul. (Ini menggantikan kebiasaan judul-lembar-spesifikasi dari pola kiencx/LITHO untuk judul; isi frame atlasnya tetap pola 48.)
(3) PENGHITUNG PECAHAN DI MANA-MANA ala europa: setiap sistem/progres tampil sebagai pecahan x / total yang gede di semua frame (LOG 9/156, PAGES 0/7, DAY 52, FINDS 22/156 + sub-penghitung per kategori) — juri ngerti progres SELURUH game dalam sekali lirik, dari frame mana pun.
(4) Kalimat mekanik tercetak GEDE + terlihat membayar di frame 1 (tetap aturan 47), frame padat tanpa ruang mati, tulisan gede-gede (aturan 48 butir 5), satu entry per kontes diiterasi — submission terakhir yang jadi final.
(5) Kedudukan: aturan 49 mengatur ARAH VISUAL + JUDUL + PENYAJIAN di atas 47/48. Lantai kebaca (jelas, kontras, kebaca thumbnail) menggantikan lantai gaya: renderer dan tingkat realisme ngikutin genre selama hukum kebaca lolos penuh.
(6) PENEGASAN GAYA (user 2026-12-07 20:54 WIB: "terapin di aturan gua pakai gaya kartun bersih"): gaya bawaan SEMUA entry game mulai sekarang = GAYA KARTUN BERSIH ala europa-nova — vektor datar cerah, bentuk tegas, warna kontras kuat, bersih terang, benda/karakter langsung jelas. Lantai realisme PS2 TIDAK lagi jadi arah visual bawaan; kostum boleh menyesuaikan genre (koran buat game kata dsb.) tapi keluarga gayanya tetap kartun bersih yang kebaca. Renderer (WebGL2 dsb.) dan pipeline karakter dimodel tetap jalan — yang berubah gaya rendernya: bersih kartun, bukan realisme muram.

---

## Addendum 2026-12-08 14:14 WIB — ATURAN 50: TULISAN HUD DIGEDEIN — HUD PADET JELAS (perintah user: "tulisanya gedein lagi sedikit biar hud padat jelas" → "terapin di aturan gua")

Dari QC HARBOURLIGHT DERBY ronde 8 (user 2026-12-08 14:01–14:14 WIB): tulisan yang "cukup kebaca" ternyata belum cukup — HUD harus terasa PADET dan JELAS.

(1) Semua tulisan HUD/panel di frame yang dinilai WAJIB digedein melampaui sekadar kebaca: font strip skor, kalimat mekanik, log, panel sistem, tag nama, dan lembar atlas/fulltime dinaikkan seragam (±+12–15% dari ukuran yang terasa pas) sampai HUD terasa PADET — tidak ada panel yang kelihatan longgar/kosong tulisannya.
(2) Naik ukuran WAJIB dibarengi cek muat per panel di frame PENUH: nol teks kepotong, nol teks keluar panel, nol tumpang-tindih baru. Panel boleh dilebarkan dan padding/line-height boleh dirapikan; isi teks TIDAK boleh dikurangi dan font TIDAK boleh dikecilkan lagi demi muat.
(3) Aturan ini memperdalam aturan 48 butir 5 (tulisan gede-gede): standar barunya = **HUD PADET JELAS di semua 4 frame**, diverifikasi satu per satu pada frame penuh sebelum screenshot ditunjukkan ke user.
(4) Addendum ini menjadi aturan bernomor **50** dalam set lengkap (set kini 1–50).

---

## Addendum 2026-12-09 18:09 WIB — ATURAN 51: TES ASAL-USUL (perintah user: "nah jadin aturan gua bro")

Dari sesi pinball + bedah OLD LIGHT (user 2026-12-09 18:02–18:09 WIB): sebelum submit di chat sebelah, user nanya ke pembuatnya "mana awal mula terbangnya ini pesawat" — dan pertanyaan itu jadi tesnya. Di chat ini user mengesahkannya jadi aturan: "nah jadin aturan gua bro".

(1) Sebelum satu build game BERANI ditunjukkan ke user (apalagi di-submit), Muse WAJIB bisa menjawab pertanyaan asal-usul tentang game itu sendiri: SIAPA tokohnya? AWAL MULA dia berangkat dari mana? APA yang dia kejar? SIAPA lawannya? Keempatnya harus bisa dijawab dari isi game-nya, bukan karangan sesudahnya.
(2) Kalau satu pun nggak bisa dijawab, game itu BELUM punya cerita — yang dia punya cuma sistem yang ditempel nama. Build TIDAK siap tampil: kembali ke brief, tanam ceritanya dulu (tokoh bernama, asal-usul, tujuan, rival bernama), baru bangun lagi.
(3) Tes ini adalah gerbang dari ATURAN CERITA (tiap game wajib ada ceritanya — user 2026-12-09 18:05 WIB). Bukti yang melahirkannya: OLD LIGHT (quick-lark-12) rank 1 kontes luar angkasa di 90,85% dengan premis satu kalimat dan dunia yang punya masa lalu; Kestrel kita rank 781 di 64,59% dengan 193 situs dan nol kisah; TIDEBELL versi pelabuhan malam ngalahin PEARL REEF di mata user karena dunianya hidup.
(4) Addendum ini menjadi aturan bernomor **51** dalam set lengkap (set kini 1–51, urut tanpa nomor kosong).

---

## Addendum 2026-12-09 19:28 WIB — ATURAN 52: SHOT WAJIB PINDAH TEMPAT (perintah user: "ya li ganti lah shotnya" → "jadiin aturan gua")

Dari QC STARFAIR (user 2026-12-09 19:27–19:28 WIB): "ini ada cerita tapi knpa shotnya masih di situ situ aja?" — entry-nya sudah punya cerita (lolos aturan 51), tapi frame 1/2/4-nya bidikan meja yang sama dari sudut yang sama; cuma isi panelnya yang berganti.

(1) Empat frame yang dinilai WAJIB empat bidikan yang BERBEDA TEMPAT dan/atau SKALA di dalam dunia yang sama — kamera harus jalan: bidikan lebar pembuka → tempat keputusan dari sudut lain (mis. level tanah di loket) → atlas/peta skala besar → finale dari jarak lain (mis. bidikan lebar dari bukit). Cerita yang cuma jalan di teks panel sementara kameranya diam = GAGAL aturan ini.
(2) Acuan: OLD LIGHT — frame-nya berpindah dari permukaan planet ke peta bintang ke rute pelayaran; tiap bab beda tempat, beda skala, jadi ceritanya terasa BERANGKAT. Empat frame satu meja dari satu sudut (pola lama PEARL REEF/STARFAIR v1) adalah anti-polanya.
(3) Aturan ini melengkapi aturan 48 (4 frame = 4 bab): bab yang berbeda WAJIB juga bidikan yang berbeda. Semua gerbang lain tetap: penghitung pecahan di semua frame, nol tabrakan/potongan teks, ukuran dan main.ts.
(4) Addendum ini menjadi aturan bernomor **52** dalam set lengkap (set kini 1–52, urut tanpa nomor kosong).

---

## Addendum 2026-12-09 19:30 WIB — ATURAN 53: CERITA HARUS SINKRON — SHOT WAJIB MENGAMBIL CERITANYA (perintah user: "ceritanya harus sinkron harus ada shoot yg ngambil cerita itu — jadiin aturan gua")

Penajaman aturan 51/52 dari QC STARFAIR (user 2026-12-09 19:30 WIB). Punya cerita (51) dan shot pindah tempat (52) belum cukup kalau shot-nya tidak memotret momen ceritanya sendiri.

(1) Setiap ketukan (beat) cerita yang diklaim di lembar WAJIB punya shot yang MENGAMBIL momen itu secara visual: premis frame 1 harus terlihat kejadiannya (bukan cuma tertulis), keputusan harus terlihat diambil di tempat keputusannya, finale harus terlihat diperoleh. Teks panel yang menceritakan sesuatu yang tidak kelihatan di bidikannya = TIDAK SINKRON = GAGAL.
(2) Uji sinkronnya: tutup semua teks di frame — gambarnya saja harus masih menceritakan beat yang sama. Kalau gambar tanpa teks cuma pemandangan generik, shot itu belum mengambil ceritanya.
(3) Kedudukan: aturan 53 mengikat 51 (ada cerita) dan 52 (shot pindah) jadi satu hukum: cerita → beat → shot yang memotret beat-nya, berurutan antar 4 frame.
(4) Addendum ini menjadi aturan bernomor **53** dalam set lengkap (set kini 1–53, urut tanpa nomor kosong).

---

## Addendum 2026-12-09 19:49 WIB — ATURAN 54: ALUR CERITA AWAL→SELESAI DISESUAIKAN DENGAN SHOTNYA (perintah user: "alur cerita dari awal sampe selai di sesuakian dengan shotnya jadikan aturan gua")

Dari pertanyaan user atas STARFAIR (2026-12-09 19:47 WIB): "shot yg bagian awal ceritanya yg mana bro trs yg ahirnya yg mana?" — di STARFAIR urutan lembarnya frame 1 = puncak 19:10, frame 2 = awal malam 18:02; alur ceritanya tidak terbaca dari urutan shot-nya.

(1) Urutan 4 shot WAJIB mengikuti alur cerita dari AWAL sampai SELESAI: shot 1 = beat pembuka cerita, shot 2 = ketegangan/keputusan yang menanjak, shot 3 = atlas/skala dunia (bab pembuktian tempat, di luar jam alur), shot 4 = finale/konsekuensi. Pembaca yang membuka frame 1-2-3-4 berurutan harus menonton ceritanya berjalan dari awal sampai tamat.
(2) Penanda waktu/status di tiap frame harus konsisten dengan urutan itu (jam/status frame berikutnya tidak boleh lebih awal dari frame sebelumnya, kecuali bab atlas).
(3) Kedudukan terhadap aturan 48: urutan bab mengikuti ATURAN INI — kebiasaan "frame 1 = aksi puncak" TIDAK lagi membenarkan urutan acak; ketegangan puncak hidup di shot 2. Shot 1 tetap WAJIB adegan hidup yang sedang bergerak (gerbang dibuka, bola pertama jalan) — BUKAN menu, BUKAN layar judul diam.
(4) Addendum ini menjadi aturan bernomor **54** dalam set lengkap (set kini 1–54, urut tanpa nomor kosong).

## Addendum 2026-12-10 22:40 WIB — ATURAN 55: WARNA FONT OREN NYALA + KUNING, TULISAN RAPI DI SATU KOTAK SISI (perintah user: "nah gua suka warna fontya bro jadiin aturan gua")

Dari QC TEMPER #9 kiencx → STARFAIR v3 (user 2026-12-10 22:34–22:40 WIB): "gua juga pengen kaya gtu bro coba build persis kaya dia dari tulisanya juga nyala jelas" → "lu liat bro tulisan dia rapi di satu kotak sisi" → "warna tulisan juga jelas bro dia pake warna oren nyala dan kuning lu copy warna font nya" → "bagian angka juga copy" → "nah gua suka warna fontya bro jadiin aturan gua".

(1) WARNA FONT WAJIB: angka kunci/headline OREN NYALA (acuan sampel TEMPER #9: rail text #f0b050, angka kunci glow #ff9a2e), teks pendukung KUNING TERANG (acuan #f0d070), di atas dasar gelap, dengan perlakuan glow (shadow-glow) — tulisan harus NYALA dan JELAS kebaca dari thumbnail ±320px.
(2) SATU KOTAK SISI: semua tulisan/panel WAJIB ngumpul rapi di SATU kotak/rail sisi per frame, sejajar dan terkandung — dilarang label beterbangan di atas playfield/scene; sisa frame buat mesin/scene-nya bersih. Daftar item/toy hidup DI DALAM kotak itu.
(3) ANGKA RAKSASA: penyajian angka ikut skala pola juara — skor mono tabular raksasa, angka keputusan gede rata kanan di dalam kotak sisi; nilai tetap dari gameplay sendiri (aturan 18), yang dicopy skala + penyajiannya.
(4) Kedudukan: aturan ini mengikat aturan 44 (panel sinkron) + 50 (HUD padet jelas) jadi hukum warna+layout teks; lembar atlas krem (aturan 44) tetap boleh buat frame spesifikasi.
(5) Addendum ini menjadi aturan bernomor **55** dalam set lengkap (set kini 1–55, urut tanpa nomor kosong).

Penegasan user 2026-12-10 22:41 WIB: "catat juga semua tulisan ngumpul di sisi buat kontes game lainnya catat di aturan gua sama font nya warna nyala" — aturan 55 berlaku buat SEMUA kontes game, bukan cuma pinball: semua tulisan ngumpul di satu kotak sisi + font warna nyala (oren/kuning glow) adalah hukum layout+warna bawaan setiap entry game berikutnya.

## Addendum 2026-12-10 23:31 WIB — ATURAN 56: SEMUA HAL SINKRON, SEKecil APAPUN (perintah user: "semua game fitur, fitur, objek, tempat semua hal.! sekecil apapun harus sinkron catat di aturan gua")

Dari QC STARFAIR v3 (user 2026-12-10 23:30–23:31 WIB): figur Eli beda antara stall book, booth frame 1, dan finale — "si ely kaya gk sinkron sama shootnya" → "semua game fitur, fitur, objek, tempat semua hal.! sekecil apapun harus sinkron".

(1) SEMUA elemen game WAJIB sinkron antar frame dan dengan gameplay-nya: fitur/sistem, objek/toy, tempat/lokasi, tokoh (wajah, pakaian, warna, siluet — orang yang sama kebaca orang yang sama di semua shot), angka/penghitung/status, warna/palet, nama/istilah. Tidak ada pengecualian ukuran: sekecil apapun elemennya, kalau muncul di lebih dari satu tempat, WAJIB sama persis.
(2) Uji sinkron wajib sebelum tampil: bandingkan berdampingan (crop zoom) tiap tokoh/objek yang muncul di >1 frame; telusuri tiap angka/penghitung antar frame (tidak mundur, tidak kontradiksi); tiap fitur yang diklaim di lembar WAJIB beneran jalan di gameplay (mengikat aturan 18 + 45).
(3) Kedudukan: aturan ini menggeneralisasi aturan 53 (cerita sinkron dengan shot) ke SELURUH isi game — bukan cuma beat cerita, tapi semua hal.
(4) Addendum ini menjadi aturan bernomor **56** dalam set lengkap (set kini 1–56, urut tanpa nomor kosong).

## Addendum 2026-12-10 23:32 WIB — NOMOR 18 DIHAPUS (perintah user: "no 18 hapus aja sih kalo kosong mh")

Nomor 18 yang selama ini sengaja dikosongkan RESMI DIHAPUS dari set aturan atas perintah user. Klausul lama "aturan 18 tetap KOSONG dan tidak boleh diisi karangan" PENSIUN. Nomor aturan lain TIDAK digeser (19 tetap 19, 44 tetap 44, 55/56 tetap) supaya semua referensi lama di brief/playbook/memori tidak rusak — set kini 1–56 tanpa nomor 18. Nomor 18 tidak dipakai lagi untuk aturan baru; aturan berikutnya lanjut 57.

## Addendum 2026-12-10 23:34 WIB — RENUMBER: AUDIT MENEMUKAN SET SUDAH URUT 1–56 (perintah user: "ydh renumber"; addendum "NOMOR 18 DIHAPUS" 23:32 WIB di atas DIKOREKSI/DIGANTIKAN addendum ini)

(1) TEMUAN AUDIT: nomor 18 TIDAK kosong dan tidak pernah kosong lagi sejak renumber 2026-12-05 00:26 WIB (perintah user sendiri: "Geser nomornya: 19 jadi 18, semua urut 1-43 tanpa kosong"). Sejak itu 18 = TULISAN HARUS SESUAI FAKTA GAMEPLAY, 19 = patokan GALEMARK, dan set tumbuh urut: 44 panel sinkron, 45/46 fitur, 47 APART, 48 LITHO, 49 europa-nova, 50 HUD padet, 51–54 cerita, 55 font oren/kuning + satu kotak sisi, 56 semua hal sinkron. TOTAL = 56 aturan, urut 1–56, TANPA nomor kosong. Klaim "total 55 / 18 kosong" malam ini lahir dari boilerplate basi "(aturan 18 tetap KOSONG)" yang ikut tercopy ke addendum 51–56 — boilerplate itu sudah dibersihkan dari addendum-addendum tersebut.
(2) KEPUTUSAN: perintah renumber user ("ydh renumber", maksudnya: nomor rapat tanpa kosong) SUDAH terpenuhi oleh keadaan set saat ini, jadi TIDAK ada pergeseran nomor baru. Menggeser 19–56 turun satu sekarang justru akan menabrakkan dua aturan ke nomor 18 (tulisan-sesuai-fakta + GALEMARK) dan merusak semua rujukan yang benar. Nomor yang berlaku TETAP: 18 tulisan sesuai fakta, 39 pola kiencx, 44 panel sinkron, 45/46 fitur, 47 APART, 48 LITHO, 49 europa-nova, 50 HUD padet jelas, 51 tes asal-usul, 52 shot pindah tempat, 53 cerita sinkron, 54 alur cerita, 55 font oren nyala + kuning satu kotak sisi, 56 semua hal sinkron sekecil apapun. Aturan berikutnya = 57.
(3) TABEL PEMETAAN RIWAYAT (renumber 2026-12-05, satu-satunya pergeseran yang pernah terjadi): 19 lama → 18; 20→19; 21→20; 22→21; 23→22; 24→23; 25→24; 26→25; 27→26; 28→27; 29→28; 30→29; 31→30; 32→31; 33→32; 34→33; 35→34; 36→35; 37→36; 38→37; 39→38; 40→39; 41→40; 42→41; 43→42; 44→43. Rujukan "aturan 19" di dokumen bertanggal sebelum 2026-12-05 00:26 WIB berarti aturan 18 yang sekarang; rujukan sesudahnya yang masih menulis 19 untuk tulisan-sesuai-fakta adalah basi dan sudah dikoreksi di file kanonis.
(4) File kompilasi game-contest-rules-FULL-ID-1-45.md isinya kini 1–49 (nama file nama lama, dipertahankan karena dirujuk dari MEMORY.md dan file ini; header-nya sudah menyatakan isi sebenarnya). Aturan 50–56 teks lengkapnya ada di file ini.

Penegasan aturan 55 (user 2026-12-10 23:45 WIB): "figur di kiri tulisan di kanan semua kan udah jadi aturan gua kenapa lu langgar terus" — bunyi aturan 55 dipertegas: FIGUR/SCENE DI KIRI, SEMUA TULISAN DI KANAN. Bukan cuma "satu kotak sisi" — sisi tulisannya adalah KANAN, dan tidak ada teks/panel/ledger di kiri atau tengah. Berlaku semua frame, semua kontes game. (Pelanggaran pemicu: STARFAIR v3 frame 4 ledger di kiri-tengah, figur di tengah.)
