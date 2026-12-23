# nx-explorer-release
Windows 10/11 CLI Style File Explorer  

# nxExplorer — Panduan Penggunaan

**nxExplorer** adalah File Explorer ringan dan cepat untuk **Windows 10 / 11 (64-bit)** yang mengutamakan navigasi **keyboard-first** dan **command-driven** dalam satu jendela minimalis tanpa tumpukan menu/ribbon.

> **Catatan Kompatibilitas:** nxExplorer hanya mendukung **Windows 10 / 11 (64-bit)** dan tidak kompatibel dengan Windows 7.

---

## 1. Instalasi

Jalankan file installer **`nxExplorer-Setup.exe`**, lalu pilih salah satu mode instalasi:
- **Current User** — memasang untuk akun pengguna saat ini (tanpa hak Administrator).
- **All Users / System** — memasang untuk seluruh pengguna di komputer (meminta izin UAC/Administrator).

Selama instalasi, Anda juga dapat mengaktifkan opsi shortcut Start Menu/Desktop, menu klik kanan folder di Windows Explorer, serta penambahan ke `PATH`.

---

## 2. Mengenal Tata Letak Minimalis

1. **Title Bar & Tab Workspace (Bagian Atas)**
   - **Ikon Cepat Kiri** *(arahkan kursor untuk melihat keterangan)*:
     - **Split** (`F3`) — aktifkan/nonaktifkan tampilan dua panel (*Midnight Commander style*) khusus pada tab aktif.
     - **Hidden Eye** (`Ctrl+H`) — tampilkan/sembunyikan file *hidden*.
     - **PS Interaktif** — buka jendela PowerShell eksternal di folder aktif.
     - **Restore Columns** *(muncul otomatis jika ada kolom yang disembunyikan)* — tampilkan kembali kolom `Ext`, `Ukuran`, atau `Diubah`.
     - **Font `A-` / `A+`** — perkecil/perbesar ukuran teks (klik kanan untuk reset).
     - **`?`** (`F1`) — buka panduan penggunaan interaktif di dalam aplikasi.
   - **Tab Workspace (`[+]`)** — setiap tab memiliki **Command Bar**, status **Split-Screen**, dan folder Kiri/Kanan tersendiri.
2. **Command Bar & Badge `F2`–`F8`**
   - **Ikon `[>_]` di kiri**: arahkan kursor untuk melihat *full path* aktif, jumlah item, dan sisa disk; **klik kiri** untuk fokus Command Bar, **klik kanan** untuk menyalin path.
   - **Tombol Play (`▶`) & Badge `BG`**: jalankan perintah/aplikasi di **background** tanpa jendela console hitam. Klik **`BG`** untuk melihat daftar proses, PID, durasi, atau menghentikannya (**Kill** / **Kill All**).
   - **Badge `F2` `F5` `F6` `F7` `F8`**: tombol aksi cepat tanpa label (arahkan kursor untuk keterangan).
3. **Daftar File & Kolom Adaptif**
   - Kolom `Ext`, `Ukuran`, dan `Diubah` memiliki ikon **mata-silang** pada header untuk disembunyikan (kolom `Nama` selalu tampil). Klik kanan header mana pun atau ketik `cols` untuk menampilkan kembali.
   - **Drag & Drop dua arah**: seret satu atau banyak file terpilih keluar dari nxExplorer ke aplikasi lain (browser, chat, email, Windows Explorer, dll.), atau seret file masuk ke panel nxExplorer.

---

## 3. Daftar Perintah Command Bar

Tekan **`Ctrl+L`** (atau `` Ctrl+` ``) dari jendela mana pun — termasuk dari jendela Editor, Markdown Reader, Image Viewer, maupun Calculator — untuk langsung kembali fokus ke Command Bar utama.

### Navigasi & Pencarian
| Perintah | Fungsi |
| :--- | :--- |
| **`cd <folder>`** | Masuk ke folder tujuan (`cd ..`, `cd \`, `cd ~`). |
| **`D:`** / **`C:`** / **`E:`** | Pindah drive secara instan. |
| **`back`** / **`forward`** | Kembali atau maju di riwayat folder (`Alt+Left` / `Alt+Right`). |
| **`pwd`** / **`path`** | Menampilkan path aktif (`path clip` untuk sekaligus menyalin ke Clipboard). |
| **`bm`** / **`bm add <nama>`** | Daftar atau simpan bookmark folder persisten. |
| **`bm <nama>`** | Lompat langsung ke folder bookmark. |
| **`bm del <nama>`** / **`bm clear`** | Hapus satu bookmark atau bersihkan semua bookmark. |
| **`filter <pola>`** | Saring daftar file aktif (contoh: `filter laporan`, `filter *.pdf`, `filter sys*`). Ketik `filter` saja atau `Esc` untuk reset. |
| **`find <pola>`** | Cari file/folder secara rekursif ke seluruh sub-folder (contoh: `find *.rs`). |
| **`sort <kolom> [asc\|desc]`** | Urutkan daftar: `sort name`, `sort size`, `sort ext`, atau `sort date`. |
| **`select <pola>`** / **`unselect`** | Tandai banyak item dengan *wildcard* (contoh: `select *.jpg`) atau batalkan semua pilihan. |
| **`explorer [path]`** | Buka folder aktif (atau sorot file tertentu) di Windows File Explorer. |

### Informasi, Utilitas & PowerShell
| Perintah | Fungsi |
| :--- | :--- |
| **`disk`** / **`df`** | Tampilkan kapasitas *Free / Used / Total* seluruh drive. |
| **`stat`** / **`info`** | Statistik folder aktif dan detail item pada kursor (termasuk total ukuran sub-folder). |
| **`ports [filter]`** | Tampilkan daftar port TCP aktif beserta PID & nama proses (contoh: `ports 3000`). |
| **`hash [file]`** | Hitung checksum **SHA-256** untuk file pada kursor atau file yang disebutkan. |
| **`clip`** | Salin *full path* item terpilih (atau folder aktif) ke Clipboard Windows. |
| **`cols [ext\|size\|date]`** | Tampilkan kembali semua kolom atau toggle kolom tertentu. |
| **`tab new`** / **`tab close`** | Buka tab baru (`Ctrl+T`) atau tutup tab aktif (`Ctrl+W`). |
| **`hidden`** / **`split`** | Toggle file *hidden* (`Ctrl+H`) / toggle Split-Screen (`F3`). |
| **`?`** / **`help`** | Buka panduan interaktif (`F1`). |
| **`cls`** / **`clear`** | Bersihkan dan tutup Output Drawer. |
| **Perintah PowerShell** | Perintah native seperti `mkdir`, `ni`, `rm`, `git status`, `ipconfig`, `code .`, `notepad` berjalan langsung di folder aktif. |

---

## 4. Fitur Jendela Tambahan (Multi-Window)

### A. Editor Konfigurasi & Pembaca G-Code (`opentxt <file>` / `F4`)
- **File teks/konfigurasi biasa (maks 1 MB):** syntax highlighting untuk **JSON**, **XML**, **INI/CFG**, **TOML**, **YAML**, **LOG**, **MD**, **SQL**, dan **PS1**. Mendukung **Format (`Shift+Alt+F`)** & **Minify** plus validasi untuk JSON/XML, nomor baris, `Ctrl+S`, `Ctrl+F`, *Read-Only*, *Word Wrap* (`Alt+Z`), dan deteksi perubahan disk + *Reload*.
- **Auto-deteksi G-Code (maks 30 MB):** file `.gcode`, `.nc`, `.ngc`, `.tap`, `.cnc`, `.gco`, atau file `.txt` yang terdeteksi berisi perintah G/M-code otomatis dibuka dalam mode **G-Code** (teks monospace polos tanpa syntax highlight agar super ringan, *virtual scroll* & *Read-Only* otomatis jika > 1 MB) lengkap dengan **Side Window Indeks Kategori**:
  - Statistik ringkas: total baris, jumlah `G0`/`G1`/`G2`/`G3`, *Bounding Box* `X/Y/Z`, rentang `F`/`S`, dan daftar `Tool (T)`.
  - 13 kategori perintah (`Layer / Section`, `Rapid`, `Linear`, `Arc`, `Koordinat & Satuan`, `Homing / Probe / Dwell`, `Kompensasi & Siklus`, `Tool / Spindle / Laser`, `Suhu & Bed`, `Coolant / Fan / Aux`, `Kontrol Program`, `Komentar / Metadata`, `Lainnya`).
  - Klik kategori untuk melihat daftar baris; klik item untuk langsung lompat (*scroll* & highlight) ke baris tersebut.

### B. Pembaca Markdown (`readmd <file.md>`)
- Membuka file `.md` / `.markdown` (maks 5 MB) dalam mode baca ter-render: heading H1–H6, teks **bold**/*italic*/~~strikethrough~~/`inline code`, tabel dengan *alignment*, *task list*, *blockquote* & *callout alert* (`NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`), blok kode dengan syntax highlight + tombol **Copy**, gambar lokal, link antar file `.md`, serta **rumus matematika LaTeX** inline `$...$` dan blok `$$...$$`.
- Dilengkapi **sidebar** daftar file `.md` dalam satu folder, riwayat *Back/Forward*, `Ctrl+F` pencarian, *Reload*, dan zoom font.

### C. Image Viewer (`openimg <file>`)
- Mendukung **`.png`**, **`.jpg`/`.jpeg`**, **`.bmp`**, **`.tiff`/`.tif`**, **`.ico`** *(otomatis memilih resolusi terbesar)*, **`.svg`** *(render vektor tajam)*, plus `.gif` dan `.webp` (batas maksimal **20 MB**).
- Validasi berlapis (ekstensi + *magic bytes* / isi `<svg>` + decode nyata): file bukan gambar atau file rusak akan ditolak dan menampilkan pesan error di Output Drawer.
- Kontrol: **Fit-to-window** default, zoom (`Scroll`/`Ctrl+Scroll`/`+`/`-`/`100%`/`Fit`), **Pan** (klik-tahan-geser), **Rotasi 90°** kiri/kanan (khusus tampilan), latar *checkerboard* untuk area transparan, dan navigasi **Prev/Next (`←`/`→`)** antar gambar di folder yang sama.

### D. Calculator `DEG` Single-Instance (`calc [ekspresi]`)
- Hanya membuka **1 jendela** Calculator bergaya Windows 10. Menjalankan `calc <ekspresi>` saat jendela masih terbuka akan langsung memperbarui hasil dan memfokuskan jendela yang sama.
- Acuan sudut dalam **derajat (`DEG`)** tanpa kurung wajib: contoh `sin30`, `cos180`, `tan45`, `asin0.5`, `acos-1`, `atan1` (atau `cos(30+5)` bila perlu kurung).
- Saat mengetik di mode `calc ` pada Command Bar, input difilter otomatis:
  - `s` / `c` / `t` → `sin` / `cos` / `tan`
  - `Shift+S` / `Shift+C` / `Shift+T` → `asin` / `acos` / `atan`
  - **`Ctrl+0`** → membungkus teks ekspresi yang diblok dengan tanda kurung `(...)`.

---

## 5. Ringkasan Shortcut Keyboard

| Shortcut | Fungsi |
| :--- | :--- |
| **`Ctrl+L`** / **`` Ctrl+` ``** | Fokus ke Command Bar utama (berlaku dari semua jendela) |
| **`Tab` / `Shift+Tab`** | *Auto-complete* path maju/mundur (di daftar file saat Split: pindah panel Kiri ↔ Kanan) |
| **`Tab` 2× Cepat** | Buka popup pilihan *auto-complete* (`↑`/`↓` pilih, `Enter` terima, `Esc`/keluar fokus tutup) |
| **`Panah Bawah (↓)`** | Dari Command Bar langsung turun ke daftar file/folder |
| **`Ctrl+T` / `Ctrl+W`** | Buka tab baru / tutup tab aktif |
| **`Ctrl+Tab` / `Ctrl+Shift+Tab`** | Pindah ke tab berikutnya / sebelumnya |
| **`F1` / `F2` / `F3` / `F4`** | Panduan / Rename / Split-Screen / Open Text (`opentxt`) |
| **`F5` / `F6` / `F7` / `F8`** | Copy / Move / Buat Folder / Hapus ke Recycle Bin (`Shift+Del`: permanen) |
| **`Space` / `Insert`** | Tandai file & turun ke baris berikutnya |
| **`Ctrl+H` / `Ctrl+F` / `Ctrl+R`** | Toggle *hidden* / fokus `filter ` / muat ulang direktori |
| **`Ctrl+Scroll` / `Ctrl+=` / `Ctrl+-` / `Ctrl+0`** | Ubah ukuran font & skala UI (`Ctrl+0` reset; di mode `calc ` membungkus seleksi) |
| **Klik Kanan Teks** | Langsung menyalin teks/baris/info ke Clipboard (Output Drawer, Editor, Markdown Reader, Image Viewer, Calculator) |

---

## 6. Tips Cepat
- Setelah `Tab` melengkapi nama folder berspasi (mis. `cd "Folder Saya\"`), kursor otomatis berada **di dalam tanda kutip** sehingga tekan `Tab` berikutnya akan langsung menampilkan isi di dalam folder tersebut.
- Tekan **`Enter`** di Command Bar untuk menjalankan perintah foreground dengan Output Drawer; klik tombol **Play (`▶`)** untuk menjalankan aplikasi/perintah di **background** agar dapat dipantau dan di-**Kill** melalui **`BG`**.
