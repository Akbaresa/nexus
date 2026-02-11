# 🚀 ESA DEV /// Command Center

**ESA DEV (Stable SSH Edition)** adalah dashboard CLI berbasis PowerShell yang dirancang untuk meningkatkan produktivitas developer pengguna Windows (khususnya pengguna Laragon). Script ini menyediakan antarmuka visual (TUI) untuk memantau sistem, mengelola server SSH, mengganti versi PHP, dan menjalankan proyek coding dengan cepat.

![PowerShell](https://img.shields.io/badge/PowerShell-5.1%20%7C%207%2B-blue?logo=powershell)
![Laragon](https://img.shields.io/badge/Integrasi-Laragon-0078D4)

## ✨ Fitur Utama

1.  **System Monitor Dashboard**:
    * Visualisasi penggunaan RAM & HDD (Bar chart).
    * Status Cuaca Real-time (`wttr.in`).
    * Info Public IP & Local IP.
    * Top 15 Process (Memory Hogger).
    * Status koneksi internet (Ping).

2.  **SSH Manager**:
    * Daftar server terpusat.
    * **Auto-Copy Password** ke clipboard saat server dipilih.
    * Membuka tab baru di **Windows Terminal** dan otomatis melakukan koneksi SSH.

3.  **PHP Version Switcher**:
    * Mengganti versi PHP CLI secara instan (Environment Variable).
    * Mendukung PHP 7.4, 8.1, 8.2, 8.3 (Path Laragon).

4.  **Project Runner**:
    * Navigator file untuk folder coding (`D:\coding`).
    * Otomatis mendeteksi tipe project.
    * Menjalankan `php -S` atau `npm run dev/build` di tab Windows Terminal baru.

5.  **Git Manager**:
    * Antarmuka menu untuk `git pull`, `git push`, `git add .`, `git commit`.
    * Melihat `git log` dengan format grafik yang cantik.

6.  **Utility Tools**:
    * Task Killer (Mematikan proses berat via menu).
    * Temp Cleaner (Membersihkan folder Temp Windows).
    * Service Searcher.

## 📋 Prasyarat

Agar script berjalan maksimal, pastikan Anda memiliki:

* **PowerShell 7+** (Direkomendasikan) atau PowerShell 5.1.
* **Windows Terminal** (`wt.exe`) - Wajib untuk fitur SSH dan Project Runner.
* **Laragon** (Script ini dikonfigurasi untuk struktur folder default Laragon).
* **Oh My Posh** (Opsional, script akan melewati ini jika tidak terinstall).
* **Font Nerd Fonts** (Agar ikon folder dan bar chart terlihat benar).

## ⚙️ Konfigurasi (PENTING)

Sebelum menggunakan, Anda **HARUS** mengedit variabel di dalam script agar sesuai dengan komputer Anda:

1.  **Path Laragon & PHP**:
    Cari fungsi `Module-PhpSwitcher` dan `Shortcut functions` di bagian atas, sesuaikan path `C:\laragon\bin\php\...` dengan folder PHP di komputer Anda.

2.  **SSH Server**:
    Cari fungsi `Module-SSHManager`. Ubah bagian ini dengan kredensial server Anda:
    ```powershell
    $servers = @(
        @{ Name = "Nama Server"; IP = "1.2.3.4"; Pass = "PASSWORD_RAHASIA_ANDA" },
        # ...
    )
    ```

3.  **Folder Coding**:
    Cari variabel `$targetDir` di fungsi `Module-GitManager` dan `Module-RunDev`. Ubah `"D:\coding"` ke lokasi folder proyek Anda.

4.  **Tema Oh My Posh**:
    Sesuaikan path config `.omp.json` di baris awal script jika lokasi file Anda berbeda.

## 📦 Instalasi

### Opsi 1: Masukkan ke PowerShell Profile (Permanen)
1.  Buka PowerShell dan ketik `notepad $PROFILE`.
2.  Paste seluruh isi script ke dalam file tersebut.
3.  Simpan dan restart PowerShell.
4.  Ketik `nexus` untuk menjalankan.

### Opsi 2: Simpan sebagai Script
1.  Simpan kode sebagai `esa-dev.ps1`.
2.  Jalankan dengan perintah:
    ```powershell
    . .\esa-dev.ps1
    nexus
    ```

## 🎮 Cara Penggunaan

Setelah terinstall, cukup ketik perintah berikut di terminal:

```powershell
nexus
