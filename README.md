<p align="center">
  <img src="banner.svg" alt="Series astronot: skill Claude Code buat pejuang skripsi, TA, dan tesis" width="100%">
</p>

<p align="center">
  <a href="https://docs.claude.com/en/docs/claude-code"><img src="https://img.shields.io/badge/Claude_Code-skills-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code skills"></a>
  <img src="https://img.shields.io/badge/Bahasa-Indonesia-E11D48?style=for-the-badge" alt="Bahasa Indonesia">
  <img src="https://img.shields.io/badge/skill-5-7B5CFF?style=for-the-badge&logo=rocket&logoColor=white" alt="5 skill">
  <img src="https://img.shields.io/badge/lisensi-MIT-22C55E?style=for-the-badge" alt="Lisensi MIT">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3">
  <img src="https://img.shields.io/badge/PyMuPDF-PDF-F59E0B?style=flat-square" alt="PyMuPDF">
  <img src="https://img.shields.io/badge/openpyxl-Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="openpyxl">
  <img src="https://img.shields.io/github/stars/Afiq222/astronot?style=flat-square&color=7B5CFF" alt="stars">
</p>

# 🚀 astronot

Kumpulan skill [Claude Code](https://docs.claude.com/en/docs/claude-code) buat mahasiswa tingkat akhir yang lagi berjuang sama skripsi, TA, atau tesis. Semuanya lahir dari pengalaman nyata ngerjain proposal TA yang direvisi puluhan kali, terus dirapikan biar bisa dipakai siapa aja.

Prinsip seri ini sama semua: **naskah tetap punyamu.** Claude bantu nyusun, meriksa, dan ngejelasin, tapi keputusan tetap di tanganmu. Nggak ada yang dihapus tanpa izin, nggak ada rujukan yang dikarang, dan setiap klaim harus bisa ditunjuk halaman sumbernya.

## 🛰️ Isi repo

Tiap skill punya repo sendiri dan dipasang di sini sebagai *submodule* di folder `skills/`. Jadi kamu bisa ambil semuanya sekaligus dari repo ini, atau ambil satu skill aja dari repo aslinya.

| Skill | Buat apa | Kapan dipakai |
|---|---|---|
| ✍️ [**astronot-nulis**](https://github.com/Afiq222/astronot-nulis) | Nulis dan revisi naskah per versi, ditelaah "pemeriksa kutipan" dan "pembimbing kritis", lengkap dengan aturan gaya akademik dan pemadatan halaman | Sepanjang masa revisi |
| 🔍 [**astronot-cekkutipan**](https://github.com/Afiq222/astronot-cekkutipan) | Cek tiap kalimat bersitasi terhadap PDF sumbernya, stabilo buktinya di salinan PDF, laporan per klaim | Sebelum kirim ke dosen, sebelum sidang |
| 🔭 [**astronot-nyaripaper**](https://github.com/Afiq222/astronot-nyaripaper) | Susun *search string*, log pencarian di Excel, kriteria seleksi, alur penyaringan ala PRISMA | Waktu nyusun Bab 2 / tinjauan pustaka |
| 🎤 [**astronot-latiansidang**](https://github.com/Afiq222/astronot-latiansidang) | Claude jadi dosen penguji: bank soal dari naskahmu, simulasi tanya-jawab, rekap kelemahan | Menjelang seminar proposal / sidang |
| 🧹 [**astronot-beresinfolder**](https://github.com/Afiq222/astronot-beresinfolder) | Beresin folder TA tanpa ngehapus apa pun: inventaris, cari duplikat, salin ke struktur rapi dengan log | Kapan aja foldermu mulai kacau |

```
astronot/
├── README.md
├── banner.svg
├── LICENSE
└── skills/
    ├── astronot-nulis/          → github.com/Afiq222/astronot-nulis
    ├── astronot-cekkutipan/     → github.com/Afiq222/astronot-cekkutipan
    ├── astronot-nyaripaper/     → github.com/Afiq222/astronot-nyaripaper
    ├── astronot-latiansidang/   → github.com/Afiq222/astronot-latiansidang
    └── astronot-beresinfolder/  → github.com/Afiq222/astronot-beresinfolder
```

## 🧭 Urutan pakai yang enak

```
beresinfolder ──▶ nyaripaper ──▶ nulis ⇄ cekkutipan ──▶ latiansidang
  (rapikan)       (Bab 2)        (revisi berulang)        (siap sidang)
```

## ⚡ Pasang semua sekaligus

Butuh [Claude Code](https://docs.claude.com/en/docs/claude-code), Git, dan Python 3.

**Windows (PowerShell):**

```powershell
git clone --recurse-submodules https://github.com/Afiq222/astronot "$HOME\astronot"
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force "$HOME\astronot\skills\*" "$HOME\.claude\skills\"
pip install pymupdf openpyxl
```

**macOS / Linux:**

```bash
git clone --recurse-submodules https://github.com/Afiq222/astronot ~/astronot
mkdir -p ~/.claude/skills && cp -R ~/astronot/skills/* ~/.claude/skills/
pip install pymupdf openpyxl
```

Lalu buka Claude Code di folder TA-mu dan ketik `/astronot-nulis` (atau skill lain), atau langsung ngobrol kayak biasa: "cek kutipan Bab 2-ku", "latian sidang yuk".

> ⚠️ **Jangan pakai tombol "Download ZIP" di repo ini.** GitHub nggak ikut memasukkan isi *submodule* ke ZIP, jadi folder `skills/` bakal kosong. Kalau mau ZIP, unduh dari repo masing-masing skill (tautan di tabel di atas).

**Cuma mau satu skill?** Clone repo skill-nya langsung, misalnya:

```bash
git clone https://github.com/Afiq222/astronot-latiansidang ~/.claude/skills/astronot-latiansidang
```

## 🔄 Memperbarui

```bash
cd ~/astronot
git pull --recurse-submodules
git submodule update --remote --merge
```

Setelah itu salin ulang folder `skills/` ke `~/.claude/skills/` seperti langkah pasang.

## 🌍 Bukan cuma Claude Code

| Skill | claude.ai / Claude Desktop | ChatGPT / Gemini (ditempel manual) |
|---|---|---|
| latiansidang | ✅ penuh | ✅ penuh |
| cekkutipan | ✅ unggah naskah + PDF | ⚠️ tanpa stabilo otomatis |
| nyaripaper | ✅ termasuk log Excel | ⚠️ Excel tergantung fitur Python |
| nulis | ⚠️ tanpa subagen | ⚠️ sebagai panduan gaya dan telaah |
| beresinfolder | ❌ butuh folder lokal | ❌ butuh folder lokal |

Cara pasangnya ada di bagian **"Pakai di luar Claude Code"** di README tiap skill.

## 🪐 Catatan

Semua skill berlisensi MIT: bebas dipakai, diubah, dan dibagikan. Kalau nemu bug atau punya ide, buka *issue* di repo skill yang bersangkutan ya.
