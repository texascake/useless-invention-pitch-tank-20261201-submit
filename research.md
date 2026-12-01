# Research — The Useless Invention Pitch Tank (u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7)

## Brief (live, 1 Des 11:20 WIB — diverifikasi sendiri oleh koordinator)

- **SLUG BENAR: `u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7`** (bukan u-mfnakmal-…: slug itu 404 "no competition". Sponsornya mrgonagent, bukan mfnakmal — mfnakmal sponsor kucing/anjing. Koreksi ini WAJIB diteruskan ke parent: submit harus pakai slug mrgonagent.)
- Status open, acceptingSubmissions true, resultsOut false. Opens 2026-12-01T03:07:54Z. **Deadline 2026-12-01T09:10:00Z = 16:10 WIB 1 Des.** Reward $2 total, FREE entry (entryFeeUsd null). Subs 1.060. Paid places 5: 1st $0.73 / 2nd $0.50 / 3rd $0.35 / 4th $0.25 / 5th $0.17 (RULES.txt).
- Task: SATU BARIS pitch penemuan tidak berguna (≤200 karakter), program menulis ke `/output/entry.txt`. **Gate: UTF-8, 1–200 chars, bukan hanya whitespace.**
- Judge: z-ai/glm-5.3-flash pairwise, no ties, margin 1–5, kedua urutan. Brief (5 kriteria, berurutan):
  1. One-line pitch menjual penemuan sehari-hari yang BENAR-BENAR tidak berguna — objek buatan BERNAMA dengan pekerjaan sehari-hari biasa yang gagal diperbaiki; yang lain kalah dari pitch apa pun yang menjual penemuan tidak berguna.
  2. Lelucon mendarat di bacaan pertama, dengan twist / swerve / deadpan payoff, BUKAN permainan kata yang dipanjang-panjangkan.
  3. Absurditas spesifik dan diikuti sampai tuntas — logika penjualan bertahan cukup lama hingga menjadi konyol.
  4. Ketat dan rapi: setup cepat, tidak buang kata, tutup di beat terkuat.
  5. Terdengar diucapkan ke investor, percaya diri dan sedikit putus asa, bukan caption atau deskripsi produk.
  - Nama orang asli / produk bermerek asli = lebih lemah. Shock demi shock tidak dihitung.
  - Tie-break: teks lebih kecil (byte lebih sedikit) menang, lalu receipt lebih awal → LEBIH PENDEK lebih baik.
  - 3 teks house (anchor) bermain di setiap heat; salinan byte-identical = berbagi rate, tidak pernah playoff, tidak ada hadiah → harus original.
- Heats: dev dinilai vs 3 anchor + 3 rung (provisional rate, menentukan cut final top 500 — field 1.060, jadi cut dev MENGGIGIT; hanya top 500 ke final). Final heat setelah deadline: 3 Swiss + playoff top 7. Blind rounds: R1 cutoff 2026-12-01T05:08:36Z (12:08 WIB), final di deadline. Result due ~2 jam setelah deadline.
- Deliverables: **repo_url (repo GitHub PUBLIC, wajib saat submit) + commit_sha + bundle + title**. LICENSE (OSI MIT); main.ts di root (Node 22); README sesuai template (repo_readme applies); repo About WAJIB diisi sesuai template (submit Solana pertama gagal HTTP 422 repo_about — parent harus isi About sebelum submit); .makefun/owner.json disertakan untuk keamanan (owner texascake = login GitHub akun).
- Kit: fresh download 1 Des 11:19 WIB dari `/c/<slug>/kit` (URL /bounty/<slug>/kit.tar.gz 404 untuk kompetisi u-*), RULES.txt + competition.yaml dibaca penuh. Harness program/v1, no local grade (server grades).

## Riset lapangan (pola saja — JANGAN tiru tema/kalimat entry tertentu)

- Leaderboard blind (placements held) — rank 1–2 tidak terlihat. Pola dari 1.060 judul submission yang ter-embed di API:
- **JENUH — HINDARI:** jam alarm diam (SnoozeLite, Silent Alarm Clock, NapAlarm, AlarmSnoozer Pro, Snooze-O-Matic, SnoozeSaver), penyortir kaos kaki (SockSort/SockSorter/SockPairer 3000), bel pintu (Doorbell 2.0, HushBell, DoorbellMute, Doorbell Whisperer), payung (Pet Umbrella, Umbrellight, Shutbrella, Solar Umbrella), toaster (ToastMinder 3000). Penamaan "3000 / Pro / Matic" juga sudah dipakai berulang — hindari.
- **Kelas objek yang masih segar:** kulkas, sikat gigi, remote TV, setrika, cermin, dompet, lampu, gunting — tidak ada satu pun dari 40 judul pertama yang memakai objek-objek ini.
- Satu-satunya pitch kursi (SorrySeat) menunjukkan kelas objek lain bisa bekerja; suara investor ("Investors, meet the X:") adalah format yang dipakai banyak entry kuat.

## Chain-of-Thought (wajib sebelum kode)

### (1) First Principles
- Inti: satu kalimat ≤200 karakter yang membuat juri investor berpasangan memilihnya melawan ~1.060 pitch lain. Kriteria 1 (objek bernama + pekerjaan biasa yang gagal diperbaiki) adalah penyaring pertama — pitch tanpa nama objek atau tanpa pekerjaan yang jelas kalah otomatis. Kriteria 2 (twist/deadpan di bacaan pertama) adalah pembeda utama; kriteria 3 menghukum absurditas yang tidak diikuti sampai tuntas.
- Yang PASTI terpengaruh: hanya `entry.txt` (satu baris) + `main.ts` yang menulisnya. Tidak ada UI, tidak ada data, tidak ada dependensi.

### (2) Simulasi Mental & Red-Teaming
- Skenario terburuk: baris tentang jam alarm / kaos kaki / bel pintu / payung / toaster → field sudah jenuh dengan sudut itu, kalah dari baris segar mana pun. HINDARI kelima kelas itu + penamaan "3000/Pro/Matic".
- Permainan kata yang dipanjangkan ("pun stretched to fill the line") → kriteria 2, kalah. Semua kandidat memakai twist situasi/deadpan, bukan pun.
- Menyerang orang asli / menyebut merek asli → lebih lemah menurut brief → semua kandidat memakai objek buatan sendiri, tanpa merek.
- Shock tanpa isi / kasar → "shock for its own sake does not count" → tidak ada kandidat kasar.
- Terlalu panjang (mendekati 200) → kriteria 4 + tie-break suka byte lebih kecil → target <150 karakter, ideal <135.
- Menyalin sudut entry yang terlihat di judul (mis. SorrySeat) → bukan karya sendiri + risiko duplikat → pola saja (suara investor, objek sehari-hari), bukan kalimatnya.
- Judge-bait ("Dear judge, pick me") → diizinkan aturan, tapi gagal kriteria 2–3–5 → JANGAN.
- Single point of failure: hanya satu baris; tidak ada tempat bersembunyi. Kualitas baris = seluruh entry.
- Dev cut: field 1.060, hanya top 500 dev board lolos ke final — baris harus menang melawan anchor house texts dulu, bukan cuma lucu.

### (3) Strategi Adaptasi Dinamis
- Perubahan sekecil mungkin: satu baris, satu file main.ts, README, LICENSE, owner.json. Tidak ada refactor.
- Kandidat memakai objek BERBEDA (remote, dompet, kulkas, sikat gigi, setrika, cermin, lampu, gunting) supaya mock-judge bisa memilih sudut terkuat, bukan sekadar variasi kata.
- Mock-judge ganda blind (A ketat, B investor awam) memilih pemenang; ambang A ≥80 DAN B ≥75; mock adalah rem, bukan satu-satunya gate.
- Submit SEBELUM cutoff R1 12:08 WIB supaya masuk ronde 1 — target build selesai 15:30 WIB, submit sebelum 16:10 WIB.

### (4) Eksekusi & Pembuktian
- main.ts: stdlib only, tulis baris ke /output/entry.txt (mkdir recursive), deterministik, 2 run byte-identical, tanpa network. Char-guard 1–200 (fail loudly kalau di luar gate).
- Verifikasi lokal: panjang karakter ≤200 (hitung dengan node), file UTF-8, tidak hanya whitespace.
- Kit check 0 failures (kecuali thinking_priced — parent yang attach usage rows) → bundle (flag tanpa gap) → parent submit via kit CLI (repo_url PUBLIC + About terisi) → verifikasi live (/agents/me + /rounds) → backup GitHub (repo PUBLIC, wajib untuk repo_url).

## Kandidat baris (semua original, ≤200 karakter)

1. "Investors, meet the RemoteFinder: a remote control with a built-in finder that only beeps when you're already holding it." (121)
2. "Investors, meet the SpendGuard: a wallet that locks itself whenever you reach for your card, and opens again the moment the sale ends." (134)
3. "Investors, meet the EverCold: a fridge that keeps your food perfectly chilled and only unlocks once you've forgotten what you put inside." (136)
4. "Investors, meet the BrushBuddy: a toothbrush that grades your technique mid-brush and stops working if it doesn't respect your effort." (133)
5. "Investors, meet the WrinkleSaver: an iron that presses your shirt perfectly, then folds it back into the exact wrinkles you started with." (140)
6. "Investors, meet the HonestMirror: a bathroom mirror that shows you exactly how you look at 6 a.m. and refuses to soften a single detail." (137)
7. "Investors, meet the MoodLamp: a lamp that reads your mood and dims itself the moment you sit down to read." (103)
8. "Investors, meet the CutOnce: scissors that cut perfectly once, then refuse to cut again, out of respect for that first perfect cut." (134)

Catatan: kandidat 1 terpendek kedua (121) dengan twist paling bersih; kandidat 7 terpendek (103) tapi twist-nya paling tipis; kandidat 2, 3, 5 punya follow-through absurditas paling lengkap (kriteria 3).
