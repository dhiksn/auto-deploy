# Arsitektur AutoDeploy AI

Dokumen ini menjelaskan struktur repository, fitur, alur kerja, komponen internal, konfigurasi, dan mekanisme teknis dari **AutoDeploy AI** (`autodeploy-ai` v1.8.7).

---

## 1. Gambaran Umum

**AutoDeploy AI** adalah tool CLI berbasis Python (single-module) yang mengotomatisasi alur deploy project ke GitHub dalam satu perintah `autodeploy`:

- Otomatisasi `git init`, `git checkout -b`, dan `git remote add origin` untuk project baru.
- Validasi keberadaan repository GitHub melalui GitHub REST API sebelum inisialisasi.
- Pembuatan pesan commit otomatis menggunakan AI (Conventional Commits) dari `git diff --staged`.
- Penanganan otomatis error autentikasi GitHub (multi-akun) dengan menghapus credential lama dan retry push interaktif.
- Antarmuka terminal modern berbasis `rich` dan `prompt_toolkit`.

---

## 2. Struktur File & Repository

Seluruh logika aplikasi berada dalam satu modul utama ([deploy.py](deploy.py)), didukung oleh file packaging dan dokumentasi.

```text
auto-deploy/
├── deploy.py              # Modul utama CLI (seluruh logika, UI, AI, Git, wizard)
├── pyproject.toml         # Metadata paket PyPI, dependensi, & entry point `autodeploy`
├── requirements.txt       # Daftar dependensi runtime (rich, prompt_toolkit)
├── requirements-dev.txt   # Dependensi development & publish (build, twine)
├── MANIFEST.in            # File non-Python yang disertakan dalam distribusi source
├── publish.ps1            # Script PowerShell untuk clean, build, dan upload ke PyPI
├── .env.example           # Template konfigurasi environment variable
├── .gitignore             # Pengecualian file lokal (.env, venv, __pycache__, *.egg-info)
├── README.md              # Dokumentasi penggunaan dan instalasi
├── Tawal.png              # Screenshot tampilan awal / setup deploy
├── Takhir.png             # Screenshot tampilan hasil deploy
└── uninstall.png          # Screenshot tampilan proses uninstall
```

**Catatan packaging:**
- Entry point console script: `autodeploy = "deploy:main_cli"` (di [pyproject.toml](pyproject.toml)).
- Target Python: `>=3.10`.
- Dependensi runtime: `rich>=13.0.0` dan `prompt_toolkit>=3.0.0`.
- [deploy.py](deploy.py) juga memiliki helper `_ensure()` yang dapat menginstal `rich` dan `prompt_toolkit` otomatis via `pip` jika modul belum terpasang.

---

## 3. Perintah CLI (Flags & Mode)

Parsing argumen dilakukan langsung di `main_cli()` melalui `sys.argv[1:]`:

| Perintah | Fungsi Terkait | Deskripsi |
|---|---|---|
| `autodeploy` | `deploy()` | Deploy perubahan pada repo yang sudah memiliki remote (atau meminta URL jika belum). |
| `autodeploy <url>` | `deploy(github_url)` | Deploy sekaligus melakukan inisialisasi/set remote `origin` ke URL GitHub yang diberikan. |
| `autodeploy --history` | `run_history(10)` | Menampilkan 10 commit terakhir dengan format badge tipe commit berwarna. |
| `autodeploy --history <n>` | `run_history(n)` | Menampilkan `n` commit terakhir. |
| `autodeploy --switch-provider` | `run_switch_provider()` | Mengganti provider AI aktif sambil mempertahankan API key lama di config. |
| `autodeploy --update` / `--upgrade` | `run_update()` | Memeriksa versi terbaru di PyPI dan menawarkan upgrade via `pip install --upgrade`. |
| `autodeploy --setup` | `run_setup_wizard()` | Menjalankan ulang wizard konfigurasi pertama kali dari awal. |
| `autodeploy --uninstall` | `run_uninstall()` | Menghapus config file dan menjalankan script latar belakang untuk uninstall paket. |
| `autodeploy -h` / `--help` | `run_help()` | Menampilkan daftar perintah dan ringkasan konfigurasi aktif (provider, model, path config). |

Jika pengguna menjalankan `autodeploy` tanpa flag khusus dan `is_configured()` mengembalikan `False`, program otomatis membuka `run_setup_wizard()` sebelum melanjutkan proses `deploy()`.

---

## 4. Arsitektur Modul ([deploy.py](deploy.py))

Secara internal, [deploy.py](deploy.py) dibagi menjadi 10 blok fungsional:

| Bagian | Fungsi / Komponen Utama | Peran |
|---|---|---|
| **Bootstrap & Env** | `_ensure`, `_parse_env_file`, `_get_config_path`, `load_env` | Fix encoding UTF-8 di Windows, auto-install dependensi, dan memuat file `.env` berjenjang. |
| **Setup Wizard** | `is_configured`, `PROVIDERS`, `_provider_table`, `run_setup_wizard` | Panduan interaktif pertama kali untuk memilih provider AI, validasi format API key, dan menulis config global. |
| **Uninstall** | `run_uninstall` | Menghapus config, lalu memicu script temporer Python di background agar file `.exe`/script tidak terkunci saat uninstall. |
| **UI Helpers** | `ui_banner`, `card`, `hint`, `kv`, `badge`, `gradient_text`, `commit_text`, `remote_text`, `working`, `ask`, `ui_header`, `ui_done`, `ui_error`, `ui_success` | Sistem desain terminal (tema teal–emerald–lime, panel rounded, spinner transient, hyperlink GitHub yang bisa diklik, dan timing per langkah). |
| **Git Helpers** | `run`, `spin_run`, `git_has_changes`, `git_has_unpushed_commits`, `git_current_branch`, `git_remote_url`, `git_diff_staged` | Wrapper `subprocess.run` untuk operasi Git, deteksi perubahan/commit yang belum di-push, dan pengambilan diff staged. |
| **AI Commit Message** | `_build_prompt`, `_call_openai`, `_call_groq`, `_call_openrouter`, `_call_cloudflare`, `_call_ollama`, `generate_commit_message` | Integrasi HTTP murni (`urllib.request`) ke 5 provider AI untuk menghasilkan satu baris Conventional Commit (`max 72 chars`). |
| **Credential Helpers** | `is_auth_error`, `clear_github_credentials` | Deteksi error autentikasi GitHub dan pembersihan credential melalui `cmdkey` (Windows) serta `git credential reject` (lintas platform). |
| **Validation** | `validate_github_url` | Normalisasi URL (`https` atau `git@github.com:`) dan pengecekan keberadaan repo via `https://api.github.com/repos/{owner}/{repo}`. |
| **Main Deploy Flow** | `_new_repo_body`, `deploy` | Orkestrasi penuh dari inisialisasi repo baru, staging, generate commit, commit, push, hingga auto-recovery auth error. |
| **Sub-fitur & Entry** | `run_history`, `run_switch_provider`, `_fetch_latest_version`, `_version_tuple`, `run_update`, `run_help`, `main_cli` | Fitur tambahan riwayat commit, ganti provider, cek update PyPI, halaman bantuan, dan dispatcher utama CLI. |

---

## 5. Alur Kerja Deploy (`deploy()`)

```mermaid
flowchart TD
    A["autodeploy [url]"] --> B{"Sudah dikonfigurasi?"}
    B -- Tidak --> W["run_setup_wizard()"]
    W --> C
    B -- Ya --> C["ui_splash()"]
    C --> D{".git ada?"}

    D -- Tidak --> E["Minta URL GitHub (jika kosong)"]
    E --> F["validate_github_url() via GitHub API"]
    F -- Tidak valid --> E
    F -- Valid --> G["git init + checkout -b DEFAULT_BRANCH + remote add origin"]
    G --> I

    D -- Ya --> H{"Remote origin ada?"}
    H -- Tidak --> H1["Minta URL GitHub & set remote origin"]
    H1 --> I
    H -- Ya --> I["Tampilkan Session Header"]

    I --> J{"Ada perubahan / commit belum di-push?"}
    J -- Tidak ada --> J1["Card: No changes & exit(0)"]
    J -- "Clean tapi ada unpushed" --> P["git push -u origin <branch>"]

    J -- "Ada perubahan" --> K["git add ."]
    K --> L["git diff --staged"]
    L --> M["generate_commit_message(diff)"]
    M --> N["User Enter (terima) / Ketik manual (override)"]
    N --> O["git commit -m <msg>"]
    O --> P

    P --> Q{"Push berhasil?"}
    Q -- Ya --> R["ui_success()"]
    Q -- Tidak --> S{"is_auth_error()?"}
    S -- Tidak --> T["ui_error() & exit(1)"]
    S -- Ya --> U["clear_github_credentials()"]
    U --> V["Retry git push (interactive=True)"]
    V --> Q2{"Retry berhasil?"}
    Q2 -- Ya --> R
    Q2 -- Tidak --> T
```

---

## 6. Sistem Konfigurasi & `.env`

Konfigurasi dimuat secara berjenjang di `load_env()` dengan urutan prioritas dari terendah ke tertinggi (nilai berikutnya menimpa nilai sebelumnya):

1. **Global per platform** (`_get_config_path()`):
   - Windows: `C:\ProgramData\autodeploy\config.env` (atau `%PROGRAMDATA%\autodeploy\config.env`)
   - Linux / macOS: `~/.autodeploy.env`
2. **Folder script**: `<dir deploy.py>/.env` (berguna saat development lokal)
3. **Current working directory**: `./.env` (override tertinggi untuk proyek spesifik)

### Daftar Variabel Konfigurasi

| Variabel | Provider | Default di `deploy.py` | Keterangan |
|---|---|---|---|
| `AI_PROVIDER` | Semua | `openrouter` | Pilihan: `openrouter`, `cloudflare`, `groq`, `ollama`, `openai`. |
| `OPENROUTER_API_KEY` | OpenRouter | `""` | Harus diawali `sk-or-` (panjang > 20). |
| `OPENROUTER_MODEL` | OpenRouter | `google/gemma-4-31b-it:free` | Mendukung retry otomatis HTTP `429` (hingga 3x) & menghapus tag `<think>...</think>`. |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare | `""` | Minimal 32 karakter. |
| `CLOUDFLARE_API_TOKEN` | Cloudflare | `""` | Panjang > 20. |
| `CLOUDFLARE_MODEL` | Cloudflare | `@cf/meta/llama-4-scout-17b-16e-instruct` | Model Workers AI. |
| `GROQ_API_KEY` | Groq | `""` | Harus diawali `gsk_` (panjang > 20). |
| `GROQ_MODEL` | Groq | `llama3-8b-8192` | Di wizard / switch-provider / `.env.example`: `llama-3.1-8b-instant`. |
| `OPENAI_API_KEY` | OpenAI | `""` | Harus diawali `sk-` (panjang > 20). |
| `OPENAI_MODEL` | OpenAI | `gpt-4o-mini` | Model OpenAI Chat Completions. |
| `OLLAMA_URL` | Ollama | `http://localhost:11434` | Mendukung instance lokal, Docker, atau VPS. |
| `OLLAMA_MODEL` | Ollama | `llama3` | Di wizard / switch-provider / `.env.example`: `llama3.2:latest`. |
| `DEFAULT_BRANCH` | Git | `main` | Nama branch awal saat `git init` atau fallback branch. |

---

## 7. Integrasi Provider AI

Semua request HTTP dibuat memakai pustaka standar `urllib.request` tanpa SDK pihak ketiga.

- **Batas panjang diff (`git_diff_staged`)**:
  - `ollama`: maksimal **1.500** karakter diff (mencegah timeout pada model lokal/VPS).
  - Provider cloud lainnya: maksimal **3.500** karakter diff.
- **Prompt (`_build_prompt`)**: Meminta satu baris pesan commit berbahasa Inggris dengan format `<type>(<scope>): <short description>`, tipe `feat|fix|docs|style|refactor|chore|test`, maksimal 72 karakter.
- **Karakteristik khusus tiap provider**:
  - **OpenRouter** (`openrouter.ai/api/v1/chat/completions`): Retry otomatis hingga 3 kali saat HTTP `429` dengan jeda bertahap (`5s`, `10s`) dan membersihkan blok `<think>...</think>` untuk model reasoning.
  - **Cloudflare Workers AI** (`api.cloudflare.com/client/v4/accounts/{id}/ai/run/{model}`): Mengirim payload tanpa field `model` (nama model berada di path URL).
  - **Groq** (`api.groq.com/openai/v1/chat/completions`): Menyertakan header `User-Agent` browser untuk menghindari pemblokiran default `urllib`.
  - **OpenAI** (`api.openai.com/v1/chat/completions`): Menggunakan `max_tokens: 100` dan `temperature: 0.3`.
  - **Ollama** (`{OLLAMA_URL}/api/generate`): Dijalankan di *daemon thread* dengan timeout 180 detik dan loop `t.join(timeout=0.2)` agar tetap responsif terhadap `Ctrl+C`.
- **Fallback manual**: Jika panggilan AI gagal karena jaringan, API key, atau error lainnya, CLI menampilkan peringatan dan langsung meminta pengguna mengetik pesan commit secara manual.

---

## 8. Penanganan Error & Multi-Akun GitHub

1. **Validasi URL Repository (`validate_github_url`)**:
   - Menolak format non-GitHub atau path yang tidak memiliki `<owner>/<repo>`.
   - HTTP `404` menghentikan alur init dan meminta pengguna membuat repo dulu di `https://github.com/new`.
   - HTTP `403` (rate limit GitHub API) dan error jaringan/timeout dianggap *lolos* agar deploy tidak terblokir saat offline atau terkena limit API.
2. **Deteksi Auth Error (`is_auth_error`)**:
   - Mencocokkan string `stderr` (lowercase) terhadap sinyal umum seperti `authentication failed`, `authorization failed`, `invalid username or password`, `401`, `403`, `could not read username`, `permission denied`, dan `repository not found`.
3. **Auto Clear & Retry**:
   - Menghapus entri `git:https://github.com`, `git:https://www.github.com`, dan `github.com` di Windows Credential Manager via `cmdkey`.
   - Menjalankan `git credential reject` untuk membersihkan cache/store lintas platform.
   - Mengulang `git push -u origin <branch>` dengan `interactive=True` (tanpa spinner dan tanpa `capture_output`) agar prompt login/token Git tampil normal di terminal.

---

## 9. Catatan Sinkronisasi Minor yang Ditemukan

Beberapa ketidaksesuaian kecil antar file yang tercatat saat membaca codebase:

- **Default model di `deploy.py`**: Konstanta level modul memakai `GROQ_MODEL="llama3-8b-8192"` dan `OLLAMA_MODEL="llama3"`, sementara `run_setup_wizard()`, `run_switch_provider()`, dan `.env.example` memakai `llama-3.1-8b-instant` dan `llama3.2:latest`.
- **Dokumentasi `README.md` & `.env.example`**: Provider **Cloudflare Workers AI** sudah terimplementasi penuh di `deploy.py`, namun belum tercantum di tabel provider `README.md` dan `.env.example`.
- **Aset di `MANIFEST.in`**: `uninstall.png` ada di repository dan dipakai di `README.md`, tetapi belum ditambahkan ke `MANIFEST.in`.
- **Header `User-Agent`**: `validate_github_url()` masih mengirim `AutoDeploy-CLI/1.7`, sedangkan `APP_VERSION` dan `pyproject.toml` berada di versi `1.8.7`.
