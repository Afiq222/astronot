<p align="center">
  <img src="banner.svg" alt="Series astronot: skill Claude Code buat pejuang skripsi, TA, dan tesis" width="100%">
</p>

<p align="center">
  <a href="https://docs.claude.com/en/docs/claude-code"><img src="https://img.shields.io/badge/Claude_Code-skills-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code skills"></a>
  <img src="https://img.shields.io/badge/Bahasa-Indonesia-E11D48?style=for-the-badge" alt="Bahasa Indonesia">
  <img src="https://img.shields.io/badge/skill-10-7B5CFF?style=for-the-badge&logo=rocket&logoColor=white" alt="10 skill">
  <img src="https://img.shields.io/badge/lisensi-MIT-22C55E?style=for-the-badge" alt="Lisensi MIT">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3">
  <img src="https://img.shields.io/badge/PyMuPDF-PDF-F59E0B?style=flat-square" alt="PyMuPDF">
  <img src="https://img.shields.io/badge/openpyxl-Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="openpyxl">
  <img src="https://img.shields.io/github/stars/Afiq222/astronot?style=flat-square&color=7B5CFF" alt="stars">
</p>

# 🚀 astronot: teman skripsi & TA kamu di Claude Code

> **10 skill gratis** buat nulis skripsi, tugas akhir, dan tesis dalam Bahasa Indonesia: dari **cari paper**, **baca**, **nulis**, **cek kutipan**, **pangkas halaman**, sampai **latian sidang**. Open source, lisensi MIT.

Semuanya lahir dari pengalaman nyata ngerjain proposal TA yang direvisi puluhan kali. Prinsipnya satu: **naskah tetap punyamu.** Claude bantu nyusun, meriksa, dan ngejelasin, tapi keputusan di tanganmu. Nggak ada berkas yang dihapus tanpa izin, nggak ada rujukan yang dikarang, dan setiap klaim harus bisa ditunjuk halaman sumbernya.

## 😵 Lagi ngalamin ini?

| Masalahmu | Skill yang nolong |
|---|---|
| "Bingung nyari dan nyatet paper buat Bab 2" | 🔭 [nyaripaper](https://github.com/Afiq222/astronot-nyaripaper) + 📖 [bacapaper](https://github.com/Afiq222/astronot-bacapaper) |
| "Dosen bilang *baca paper-nya manual, AI sering salah*. Kutipanku aman nggak ya?" | 🔍 [cekkutipan](https://github.com/Afiq222/astronot-cekkutipan) |
| "Naskahku 52 halaman, batasnya 50" | ✂️ [padatkan](https://github.com/Afiq222/astronot-padatkan) |
| "Dosen bilang tulisanku kayak ChatGPT" | 🧑‍🎓 [humanizer-id](https://github.com/Afiq222/astronot-humanizer-id) |
| "Revisi puluhan kali, lupa versi mana yang terbaru" | ✍️ [nulis](https://github.com/Afiq222/astronot-nulis) |
| "Apa bedanya penelitianku dengan paper itu? Kebaruanku apa?" | ⚖️ [bandingin](https://github.com/Afiq222/astronot-bandingin) |
| "TA-ku eksperimen, bingung nyusun protokol dan data uji" | 🧪 [protokol](https://github.com/Afiq222/astronot-protokol) |
| "Besok sidang, takut ditanya yang aneh-aneh" | 🎤 [latiansidang](https://github.com/Afiq222/astronot-latiansidang) |
| "Folder skripsiku berantakan: final, final_revisi, final_FIX" | 🧹 [beresinfolder](https://github.com/Afiq222/astronot-beresinfolder) |

## ⚡ Pasang: kamu yang pilih

Butuh [Claude Code](https://docs.claude.com/en/docs/claude-code) dan [Git](https://git-scm.com). Satu skill itu cuma folder berisi `SKILL.md`, jadi "memasang" berarti menaruh folder itu di `~/.claude/skills/`. Pilih cara yang paling cocok buatmu:

**A. Semua skill sekaligus**

```powershell
# Windows (PowerShell)
git clone --recurse-submodules https://github.com/Afiq222/astronot "$HOME\astronot"
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force "$HOME\astronot\skills\*" "$HOME\.claude\skills\"
```

```bash
# macOS / Linux
git clone --recurse-submodules https://github.com/Afiq222/astronot ~/astronot
mkdir -p ~/.claude/skills && cp -R ~/astronot/skills/* ~/.claude/skills/
```

**B. Cuma skill yang kamu butuh**: clone repo skill-nya langsung ke folder skills, misalnya:

```bash
git clone https://github.com/Afiq222/astronot-cekkutipan ~/.claude/skills/astronot-cekkutipan
```

**C. Hanya untuk satu proyek**: taruh di `<folder-proyek>/.claude/skills/` (bukan di folder `~/.claude`), jadi skill cuma aktif di proyek itu.

Untuk fitur yang pakai PDF atau Excel: `pip install pymupdf openpyxl`.

**Perbarui:** `cd ~/astronot && git pull --recurse-submodules && git submodule update --remote --merge`, lalu salin ulang folder `skills/`.

> ⚠️ Jangan pakai tombol **Download ZIP** di repo ini: GitHub nggak ikut memasukkan isi *submodule*, jadi folder `skills/` kosong. Pakai `git clone --recurse-submodules`, atau unduh ZIP dari repo masing-masing skill.

**Lalu pakai:** buka Claude Code di folder skripsimu dan langsung ngobrol, misalnya:

- *"Cek kutipan Bab 2-ku, PDF rujukannya di folder REFERENSI."*
- *"Latian sidang yuk, naskahku di naskah.pdf."*
- *"Naskahku kelebihan 2 halaman, padatkan."*
- *"Bantu bikin search string buat tinjauan pustaka tentang <topikmu>."*

Atau ketik nama skill-nya langsung, misalnya `/astronot-nulis`.

## 🛰️ 10 skill di dalamnya

Tiap skill punya repo sendiri dan dipasang di sini sebagai *submodule* di folder `skills/`. Mau satu skill aja? Clone repo skill-nya langsung.

| Skill | Buat apa | Kapan dipakai |
|---|---|---|
| ✍️ [**astronot-nulis**](https://github.com/Afiq222/astronot-nulis) | Nulis dan revisi naskah per versi, ditelaah "pemeriksa kutipan" dan "pembimbing kritis", lengkap dengan aturan gaya akademik dan pemadatan halaman | Sepanjang masa revisi |
| 🔍 [**astronot-cekkutipan**](https://github.com/Afiq222/astronot-cekkutipan) | Cek tiap kalimat bersitasi terhadap PDF sumbernya, stabilo buktinya di salinan PDF, laporan per klaim | Sebelum kirim ke dosen, sebelum sidang |
| 🔭 [**astronot-nyaripaper**](https://github.com/Afiq222/astronot-nyaripaper) | Susun *search string*, log pencarian di Excel, kriteria seleksi, alur penyaringan ala PRISMA | Waktu nyusun Bab 2 / tinjauan pustaka |
| 🎤 [**astronot-latiansidang**](https://github.com/Afiq222/astronot-latiansidang) | Claude jadi dosen penguji: bank soal dari naskahmu, simulasi tanya-jawab, rekap kelemahan | Menjelang seminar proposal / sidang |
| 🧹 [**astronot-beresinfolder**](https://github.com/Afiq222/astronot-beresinfolder) | Beresin folder TA tanpa ngehapus apa pun: inventaris, cari duplikat, salin ke struktur rapi dengan log | Kapan aja foldermu mulai kacau |
| 📖 [**astronot-bacapaper**](https://github.com/Afiq222/astronot-bacapaper) | Catatan baca satu paper: masalah, metode, hasil, bukti dengan nomor halaman, batasan, kalimat layak kutip | Waktu baca paper buat Bab 2 |
| ⚖️ [**astronot-bandingin**](https://github.com/Afiq222/astronot-bandingin) | Tabel pembanding 2–5 paper dan paragraf kebaruan yang aman (tanpa klaim "pertama di dunia") | Waktu nulis kebaruan dan tinjauan pustaka |
| ✂️ [**astronot-padatkan**](https://github.com/Afiq222/astronot-padatkan) | Mangkas naskah yang kelebihan halaman tanpa ngubah isi dan tanpa ngerusak sitasi | Naskah mepet batas halaman |
| 🧑‍🎓 [**astronot-humanizer-id**](https://github.com/Afiq222/astronot-humanizer-id) | Tulis ulang paragraf yang kerasa "kayak AI" jadi prosa akademik yang tenang, isi tetap sama | Kalau dosen bilang tulisanmu kayak ChatGPT |
| 🧪 [**astronot-protokol**](https://github.com/Afiq222/astronot-protokol) | Protokol eksperimen: pembekuan aturan, data *held-out*, label kebenaran, penandaan butir | TA berupa percobaan atau pembuatan sistem |

```
astronot/
├── README.md · banner.svg · LICENSE
└── skills/
    ├── astronot-nulis/          ├── astronot-bacapaper/
    ├── astronot-cekkutipan/     ├── astronot-bandingin/
    ├── astronot-nyaripaper/     ├── astronot-padatkan/
    ├── astronot-latiansidang/   ├── astronot-humanizer-id/
    └── astronot-beresinfolder/  └── astronot-protokol/
```

## 🧭 Urutan pakai yang enak

```
beresinfolder ──▶ nyaripaper ──▶ bacapaper ──▶ bandingin ──▶ nulis ⇄ cekkutipan
  (rapikan)       (cari paper)   (baca)         (kebaruan)     (revisi berulang)
                                                                   │
                      padatkan · humanizer-id ◀────────────────────┤
                      (muat halaman, gaya natural)                  ▼
                                                  protokol (TA eksperimen) ──▶ latiansidang
```

## ❓ Pertanyaan umum

**Gratis?** Skill-nya gratis dan open source (MIT). Kamu tetap butuh akses ke Claude Code.

**Ini nulisin skripsiku?** Nggak. Skill ini bantu nyari, memeriksa, merapikan, dan melatih. Naskah dan keputusannya tetap kamu yang pegang. Cek aturan kampusmu soal pemakaian AI, dan baca sendiri sumber yang kamu kutip.

**Aman buat naskahku?** Skill berjalan di komputermu lewat Claude Code; skrip-skripnya cuma membaca berkas yang kamu tunjuk dan menulis hasil ke folder yang jelas. Skill tidak menghapus berkas kamu.

**Cuma bisa di Claude Code?** Nggak. Lihat tabel di bawah untuk claude.ai, ChatGPT, dan Gemini.

**Nemu bug atau punya ide?** Buka *issue* di repo skill yang bersangkutan.

## 🌍 Bukan cuma Claude Code

| Skill | claude.ai / Claude Desktop | ChatGPT / Gemini (ditempel manual) |
|---|---|---|
| latiansidang | ✅ penuh | ✅ penuh |
| cekkutipan | ✅ unggah naskah + PDF | ⚠️ tanpa stabilo otomatis |
| nyaripaper | ✅ termasuk log Excel | ⚠️ Excel tergantung fitur Python |
| nulis | ⚠️ tanpa subagen | ⚠️ sebagai panduan gaya dan telaah |
| beresinfolder | ❌ butuh folder lokal | ❌ butuh folder lokal |
| bacapaper | ✅ unggah PDF | ✅ unggah PDF, tanpa skrip |
| bandingin | ✅ penuh | ✅ penuh |
| padatkan | ⚠️ usulan jalan, skrip PDF butuh Python | ⚠️ sebagai panduan |
| humanizer-id | ✅ penuh | ✅ penuh |
| protokol | ✅ sebagai panduan | ✅ sebagai panduan |

Cara pasangnya ada di bagian **"Pakai di luar Claude Code"** di README tiap skill.

## 🔎 English summary

**astronot** is a free, open-source collection of 10 [Claude Code](https://docs.claude.com/en/docs/claude-code) / Agent Skills for **Indonesian-language thesis, final-project (skripsi / tugas akhir) and academic writing**: systematic literature search, paper reading notes, paper comparison and novelty statements, version-by-version manuscript revision, citation checking against source PDFs (with highlighted evidence), page-limit trimming, de-"AI-sounding" rewrites, experiment protocols, thesis-defense practice, and non-destructive folder cleanup. MIT licensed.

## 🪐 Catatan

Semua skill berlisensi MIT: bebas dipakai, diubah, dan dibagikan. Kalau ini nolong, kasih ⭐ di repo ini ya.
