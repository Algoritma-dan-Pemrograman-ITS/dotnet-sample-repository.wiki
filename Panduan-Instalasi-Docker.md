# 🐳 Panduan Instalasi Docker

Dokumen ini berisi panduan langkah demi langkah untuk menginstal Docker pada sistem operasi **Linux**, **macOS** (Apple Silicon & Intel), dan **Windows**.

---

## Daftar Isi

- [Prasyarat Umum](#prasyarat-umum)
- [Instalasi Docker di Linux](#instalasi-docker-di-linux)
  - [Ubuntu / Debian](#ubuntu--debian)
  - [CentOS / RHEL / Fedora](#centos--rhel--fedora)
  - [Arch Linux](#arch-linux)
  - [Langkah Pasca-Instalasi Linux](#langkah-pasca-instalasi-linux)
- [Instalasi Docker di macOS](#instalasi-docker-di-macos)
  - [Metode 1: Docker Desktop (Rekomendasi)](#metode-1-docker-desktop-rekomendasi)
  - [Metode 2: Homebrew](#metode-2-homebrew)
  - [Perbedaan Apple Silicon vs Intel](#perbedaan-apple-silicon-vs-intel)
- [Instalasi Docker di Windows](#instalasi-docker-di-windows)
  - [Metode 1: Docker Desktop dengan WSL 2 (Rekomendasi)](#metode-1-docker-desktop-dengan-wsl-2-rekomendasi)
  - [Metode 2: Docker Desktop dengan Hyper-V](#metode-2-docker-desktop-dengan-hyper-v)
- [Verifikasi Instalasi](#verifikasi-instalasi)
- [Perintah Docker Dasar](#perintah-docker-dasar)
- [Troubleshooting](#troubleshooting)

---

## Prasyarat Umum

Sebelum memulai instalasi, pastikan hal-hal berikut:

| Komponen          | Keterangan                                                                 |
| ----------------- | -------------------------------------------------------------------------- |
| **Koneksi Internet** | Diperlukan untuk mengunduh paket dan image Docker                       |
| **Hak Akses Admin**  | Akses `sudo` (Linux/macOS) atau Administrator (Windows)                |
| **Arsitektur CPU**   | 64-bit (x86_64/amd64 atau ARM64/aarch64)                               |
| **Virtualisasi**     | Harus diaktifkan di BIOS/UEFI (khusus Windows dan beberapa distro Linux) |

---

## Instalasi Docker di Linux

### Ubuntu / Debian

#### Langkah 1: Hapus Versi Docker Lama (Jika Ada)

Jika sebelumnya sudah pernah menginstal Docker versi lama, hapus terlebih dahulu agar tidak terjadi konflik:

```bash
sudo apt-get remove docker docker-engine docker.io containerd runc
```

> **Catatan:** Perintah di atas akan menghapus paket Docker lama. Data yang ada di `/var/lib/docker/` (images, containers, volumes) **tidak akan terhapus**.

#### Langkah 2: Perbarui Daftar Paket

```bash
sudo apt-get update
```

#### Langkah 3: Instal Paket Prasyarat

Paket-paket ini diperlukan agar `apt` dapat menggunakan repositori melalui HTTPS:

```bash
sudo apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

#### Langkah 4: Tambahkan GPG Key Resmi Docker

```bash
sudo install -m 0755 -d /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

> **Untuk Debian**, ganti URL `ubuntu` dengan `debian`:
> ```bash
> curl -fsSL https://download.docker.com/linux/debian/gpg | \
>     sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
> ```

#### Langkah 5: Tambahkan Repositori Docker

**Untuk Ubuntu:**

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

**Untuk Debian:**

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

#### Langkah 6: Instal Docker Engine

```bash
sudo apt-get update

sudo apt-get install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin
```

**Penjelasan paket yang diinstal:**

| Paket                      | Fungsi                                                    |
| -------------------------- | --------------------------------------------------------- |
| `docker-ce`                | Docker Engine (Community Edition)                         |
| `docker-ce-cli`            | CLI (Command Line Interface) untuk berinteraksi dengan Docker |
| `containerd.io`            | Container runtime yang mengelola siklus hidup container   |
| `docker-buildx-plugin`     | Plugin untuk build image multi-platform                   |
| `docker-compose-plugin`    | Plugin Docker Compose untuk mengelola multi-container      |

#### Langkah 7: Verifikasi Instalasi

```bash
sudo docker run hello-world
```

Jika berhasil, Anda akan melihat pesan:

```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

---

### CentOS / RHEL / Fedora

#### Langkah 1: Hapus Versi Docker Lama

```bash
sudo yum remove docker \
    docker-client \
    docker-client-latest \
    docker-common \
    docker-latest \
    docker-latest-logrotate \
    docker-logrotate \
    docker-engine
```

#### Langkah 2: Instal Paket Prasyarat

**Untuk CentOS / RHEL:**

```bash
sudo yum install -y yum-utils
```

**Untuk Fedora:**

```bash
sudo dnf install -y dnf-plugins-core
```

#### Langkah 3: Tambahkan Repositori Docker

**Untuk CentOS / RHEL:**

```bash
sudo yum-config-manager --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
```

**Untuk Fedora:**

```bash
sudo dnf config-manager --add-repo \
    https://download.docker.com/linux/fedora/docker-ce.repo
```

#### Langkah 4: Instal Docker Engine

**Untuk CentOS / RHEL:**

```bash
sudo yum install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin
```

**Untuk Fedora:**

```bash
sudo dnf install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin
```

#### Langkah 5: Aktifkan dan Jalankan Docker

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

#### Langkah 6: Verifikasi

```bash
sudo docker run hello-world
```

---

### Arch Linux

#### Langkah 1: Instal Docker

```bash
sudo pacman -S docker docker-compose docker-buildx
```

#### Langkah 2: Aktifkan dan Jalankan Docker

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

#### Langkah 3: Verifikasi

```bash
sudo docker run hello-world
```

---

### Langkah Pasca-Instalasi Linux

Langkah-langkah berikut berlaku untuk **semua distribusi Linux** setelah Docker berhasil diinstal.

#### 1. Menjalankan Docker Tanpa `sudo`

Secara default, perintah Docker memerlukan hak akses `sudo`. Untuk menjalankan Docker tanpa `sudo`, tambahkan user Anda ke grup `docker`:

```bash
# Buat grup docker (jika belum ada)
sudo groupadd docker

# Tambahkan user saat ini ke grup docker
sudo usermod -aG docker $USER

# Aktifkan perubahan grup (atau logout dan login kembali)
newgrp docker
```

**Verifikasi:**

```bash
docker run hello-world
```

> ⚠️ **Peringatan Keamanan:** Menambahkan user ke grup `docker` memberikan hak akses setara root. Lakukan hanya pada user yang dipercaya.

#### 2. Konfigurasi Docker Agar Berjalan Saat Boot

```bash
sudo systemctl enable docker.service
sudo systemctl enable containerd.service
```

#### 3. Konfigurasi Logging (Opsional)

Untuk membatasi ukuran log container agar tidak memenuhi disk:

```bash
sudo mkdir -p /etc/docker

sudo tee /etc/docker/daemon.json <<EOF
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF

sudo systemctl restart docker
```

---

## Instalasi Docker di macOS

Docker di macOS berjalan melalui **virtual machine (VM)** ringan karena macOS tidak mendukung container Linux secara native. Docker Desktop mengabstraksi proses ini sehingga pengalaman pengguna tetap seamless.

### Persyaratan Sistem macOS

| Komponen          | Apple Silicon (M1/M2/M3/M4) | Intel                        |
| ----------------- | ---------------------------- | ---------------------------- |
| **Chip**          | Apple M1 atau lebih baru     | Intel Core generasi ke-4+    |
| **macOS**         | macOS 12 (Monterey) atau lebih baru | macOS 12 (Monterey) atau lebih baru |
| **RAM**           | Minimal 4 GB                 | Minimal 4 GB                 |
| **Disk**          | Minimal 5 GB ruang kosong    | Minimal 5 GB ruang kosong    |

---

### Metode 1: Docker Desktop (Rekomendasi)

#### Langkah 1: Unduh Docker Desktop

Kunjungi halaman resmi Docker Desktop:

🔗 [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)

Pilih installer yang sesuai:

- **Apple Silicon (M1/M2/M3/M4):** Klik tombol **"Download for Mac – Apple Silicon"**
- **Intel:** Klik tombol **"Download for Mac – Intel Chip"**

> ⚠️ **Penting:** Pastikan Anda memilih versi yang sesuai dengan arsitektur chip Mac Anda. Menginstal versi yang salah akan menyebabkan performa yang buruk atau error.

**Cara mengecek jenis chip Mac Anda:**

```bash
# Jalankan perintah berikut di Terminal
uname -m
```

- Hasil `arm64` → **Apple Silicon**
- Hasil `x86_64` → **Intel**

Atau melalui GUI: Klik logo **Apple ()** di pojok kiri atas → **About This Mac** → Lihat bagian **Chip** atau **Processor**.

#### Langkah 2: Instal Docker Desktop

1. Buka file `.dmg` yang sudah diunduh
2. **Drag and drop** ikon Docker ke folder **Applications**
3. Buka folder **Applications** dan klik dua kali **Docker.app**
4. Saat diminta, masukkan password administrator Anda
5. Tunggu hingga Docker Engine selesai memulai (ikon Docker di menu bar akan berhenti beranimasi)

#### Langkah 3: Konfigurasi Awal

Setelah Docker Desktop terbuka:

1. **Terima Terms of Service** — dibaca dan klik Accept
2. **Login (opsional)** — Anda bisa skip login akun Docker Hub
3. **Pilih pengaturan** — Docker akan mulai berjalan dengan konfigurasi default

#### Langkah 4: Verifikasi via Terminal

```bash
# Cek versi Docker
docker --version

# Cek info Docker
docker info

# Jalankan container uji coba
docker run hello-world
```

---

### Metode 2: Homebrew

Jika Anda lebih suka menggunakan Terminal dan sudah memiliki [Homebrew](https://brew.sh/) terinstal:

```bash
# Instal Docker Desktop via Homebrew Cask
brew install --cask docker
```

Setelah instalasi selesai:

1. Buka **Docker.app** dari folder Applications
2. Ikuti langkah konfigurasi awal seperti pada Metode 1

**Verifikasi:**

```bash
docker --version
docker run hello-world
```

---

### Perbedaan Apple Silicon vs Intel

| Aspek                  | Apple Silicon (ARM64)         | Intel (x86_64)               |
| ---------------------- | ----------------------------- | ---------------------------- |
| **VM Backend**         | Apple Virtualization Framework (default) atau QEMU | HyperKit atau Apple Virtualization Framework |
| **Performa**           | Sangat baik, efisien daya     | Baik                         |
| **Kompatibilitas Image** | Perlu image `linux/arm64`; image `linux/amd64` berjalan via emulasi (Rosetta 2) | Native `linux/amd64`        |
| **Multi-platform Build** | Didukung via `docker buildx`  | Didukung via `docker buildx` |

#### Menjalankan Image x86 di Apple Silicon

Beberapa image Docker hanya tersedia untuk arsitektur `amd64`. Di Apple Silicon, image tersebut akan diemulasi menggunakan Rosetta 2:

```bash
# Menjalankan image x86 secara eksplisit
docker run --platform linux/amd64 <nama_image>
```

> **Tips:** Untuk performa terbaik, selalu gunakan image yang mendukung `linux/arm64` jika tersedia.

#### Mengaktifkan Rosetta 2 (Apple Silicon)

Rosetta 2 memungkinkan emulasi yang lebih cepat untuk image `amd64`:

1. Buka **Docker Desktop** → **Settings** → **General**
2. Centang **"Use Rosetta for x86_64/amd64 emulation on Apple Silicon"**
3. Klik **Apply & Restart**

Atau instal Rosetta 2 melalui Terminal:

```bash
softwareupdate --install-rosetta --agree-to-license
```

#### Pengaturan Resource (Opsional)

Anda dapat mengatur alokasi resource Docker Desktop melalui:

**Docker Desktop** → **Settings** → **Resources**

| Resource   | Rekomendasi Apple Silicon | Rekomendasi Intel |
| ---------- | ------------------------- | ----------------- |
| **CPU**    | 4 cores                   | 2-4 cores         |
| **Memory** | 4-8 GB                    | 4-8 GB            |
| **Disk**   | 60 GB+                    | 60 GB+            |
| **Swap**   | 1-2 GB                    | 1-2 GB            |

---

## Instalasi Docker di Windows

### Persyaratan Sistem Windows

| Komponen                | Keterangan                                               |
| ----------------------- | -------------------------------------------------------- |
| **OS**                  | Windows 10 (Build 19045+) atau Windows 11                |
| **Edisi**               | Home, Pro, Enterprise, atau Education                    |
| **Arsitektur**          | 64-bit (x86_64 atau ARM64)                               |
| **RAM**                 | Minimal 4 GB                                             |
| **Virtualisasi**        | Harus diaktifkan di BIOS/UEFI                            |
| **WSL 2** *(rekomendasi)* | Windows Subsystem for Linux versi 2                    |

---

### Metode 1: Docker Desktop dengan WSL 2 (Rekomendasi)

WSL 2 adalah backend yang **direkomendasikan** karena memberikan performa terbaik dan kompatibilitas penuh dengan container Linux.

#### Langkah 1: Aktifkan Fitur Windows yang Diperlukan

Buka **PowerShell** sebagai **Administrator** dan jalankan:

```powershell
# Aktifkan WSL
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart

# Aktifkan Virtual Machine Platform
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

**Restart komputer Anda** setelah kedua perintah selesai.

#### Langkah 2: Instal WSL 2

Setelah restart, buka kembali **PowerShell** sebagai **Administrator**:

```powershell
# Instal WSL 2 dengan distribusi default (Ubuntu)
wsl --install

# Atau instal WSL 2 tanpa distribusi
wsl --install --no-distribution
```

Jika WSL sudah terinstal sebelumnya, pastikan versi 2 yang digunakan:

```powershell
# Set WSL 2 sebagai default
wsl --set-default-version 2

# Cek versi WSL
wsl --version
```

> **Catatan:** Jika perintah `wsl --install` gagal, unduh dan instal **WSL 2 Linux Kernel Update Package** secara manual dari:
> 🔗 [https://aka.ms/wsl2kernel](https://aka.ms/wsl2kernel)

#### Langkah 3: Unduh dan Instal Docker Desktop

1. Kunjungi: 🔗 [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
2. Klik **"Download for Windows"**
3. Jalankan file **Docker Desktop Installer.exe**
4. Pada dialog instalasi, pastikan opsi berikut **dicentang**:
   - ✅ **Use WSL 2 instead of Hyper-V** (rekomendasi)
   - ✅ **Add shortcut to desktop**
5. Klik **Ok** dan tunggu proses instalasi selesai
6. Klik **Close and restart** untuk me-restart komputer

#### Langkah 4: Konfigurasi Docker Desktop

Setelah restart:

1. Buka **Docker Desktop** dari Start Menu atau shortcut desktop
2. **Terima Terms of Service**
3. **Login (opsional)** — bisa di-skip
4. Pastikan WSL 2 backend aktif:
   - Buka **Settings** → **General**
   - Centang ✅ **"Use the WSL 2 based engine"**
   - Klik **Apply & Restart**

#### Langkah 5: Integrasikan dengan Distribusi WSL

1. Buka **Settings** → **Resources** → **WSL Integration**
2. Aktifkan toggle untuk distribusi Linux yang ingin digunakan (misalnya **Ubuntu**)
3. Klik **Apply & Restart**

Ini memungkinkan Anda menjalankan perintah `docker` langsung dari terminal WSL.

#### Langkah 6: Verifikasi

Buka **PowerShell**, **Command Prompt**, atau **terminal WSL**:

```bash
# Cek versi Docker
docker --version

# Cek Docker Compose
docker compose version

# Jalankan container uji coba
docker run hello-world
```

---

### Metode 2: Docker Desktop dengan Hyper-V

> ⚠️ **Catatan:** Hyper-V hanya tersedia pada Windows 10/11 edisi **Pro**, **Enterprise**, dan **Education**. Edisi **Home** tidak mendukung Hyper-V.

#### Langkah 1: Aktifkan Hyper-V

Buka **PowerShell** sebagai **Administrator**:

```powershell
# Aktifkan Hyper-V
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
```

Atau melalui GUI:

1. Buka **Control Panel** → **Programs** → **Turn Windows features on or off**
2. Centang ✅ **Hyper-V**
3. Klik **OK** dan restart komputer

#### Langkah 2: Aktifkan Virtualisasi di BIOS

Jika virtualisasi belum aktif:

1. Restart komputer dan masuk ke **BIOS/UEFI** (tekan `F2`, `F10`, `Del`, atau tombol lain tergantung merk komputer)
2. Cari pengaturan **Intel VT-x** (Intel) atau **AMD-V** (AMD)
3. **Aktifkan** (Enable) virtualisasi
4. Simpan dan restart

**Cara mengecek apakah virtualisasi sudah aktif:**

```powershell
# Buka PowerShell dan jalankan
systeminfo | findstr /i "Virtualization"
```

Hasil yang diharapkan:

```
Hyper-V Requirements:     VM Monitor Mode Extensions: Yes
                          Virtualization Enabled In Firmware: Yes
```

#### Langkah 3: Instal Docker Desktop

Sama seperti Metode 1 (Langkah 3), namun pada dialog instalasi:

- Pilih **Hyper-V** sebagai backend (jangan centang WSL 2)

#### Langkah 4: Verifikasi

```bash
docker --version
docker run hello-world
```

---

## Verifikasi Instalasi

Setelah instalasi selesai (di platform manapun), jalankan perintah-perintah berikut untuk memastikan Docker terinstal dengan benar:

### 1. Cek Versi Docker

```bash
docker --version
```

Contoh output:

```
Docker version 27.5.1, build 9f9e405
```

### 2. Cek Versi Docker Compose

```bash
docker compose version
```

Contoh output:

```
Docker Compose version v2.32.4
```

### 3. Cek Informasi Sistem Docker

```bash
docker info
```

Perintah ini menampilkan informasi lengkap tentang instalasi Docker, termasuk:

- Jumlah container (running, paused, stopped)
- Jumlah images
- Server version
- Storage driver
- Kernel version
- Operating System

### 4. Jalankan Container Uji Coba

```bash
docker run hello-world
```

### 5. Uji Coba Container Interaktif

```bash
# Jalankan container Ubuntu interaktif
docker run -it ubuntu bash

# Di dalam container, jalankan:
cat /etc/os-release
exit
```

---

## Perintah Docker Dasar

Berikut adalah perintah-perintah Docker dasar yang perlu diketahui setelah instalasi:

### Manajemen Container

```bash
# Melihat container yang sedang berjalan
docker ps

# Melihat semua container (termasuk yang berhenti)
docker ps -a

# Menjalankan container
docker run <nama_image>

# Menjalankan container di background (detached mode)
docker run -d <nama_image>

# Menjalankan container dengan port mapping
docker run -d -p 8080:80 <nama_image>

# Menghentikan container
docker stop <container_id>

# Menjalankan kembali container yang berhenti
docker start <container_id>

# Menghapus container
docker rm <container_id>

# Menghapus semua container yang berhenti
docker container prune
```

### Manajemen Image

```bash
# Melihat daftar image
docker images

# Mengunduh image dari Docker Hub
docker pull <nama_image>

# Menghapus image
docker rmi <image_id>

# Menghapus semua image yang tidak terpakai
docker image prune -a
```

### Manajemen Volume

```bash
# Melihat daftar volume
docker volume ls

# Membuat volume
docker volume create <nama_volume>

# Menghapus volume
docker volume rm <nama_volume>

# Menghapus semua volume yang tidak terpakai
docker volume prune
```

### Docker Compose

```bash
# Menjalankan semua service (di background)
docker compose up -d

# Menghentikan semua service
docker compose down

# Melihat log service
docker compose logs -f

# Melihat status service
docker compose ps

# Rebuild dan jalankan ulang
docker compose up -d --build
```

---

## Troubleshooting

### Linux

| Masalah | Solusi |
| ------- | ------ |
| `permission denied while trying to connect to the Docker daemon socket` | Tambahkan user ke grup docker: `sudo usermod -aG docker $USER`, lalu logout dan login kembali |
| `Cannot connect to the Docker daemon` | Pastikan Docker service berjalan: `sudo systemctl start docker` |
| `docker: command not found` | Pastikan Docker sudah terinstal dan PATH sudah benar |
| `Error starting daemon: SELinux is not supported` | Nonaktifkan SELinux atau set ke permissive: `sudo setenforce 0` |

### macOS

| Masalah | Solusi |
| ------- | ------ |
| Docker Desktop tidak bisa dibuka | Pastikan macOS versi 12+ dan Rosetta 2 terinstal (Apple Silicon) |
| Container sangat lambat | Kurangi jumlah file yang di-mount; gunakan volume bernama |
| `image platform does not match` | Tambahkan `--platform linux/amd64` atau gunakan image multi-arch |
| Docker menggunakan terlalu banyak RAM | Atur limit di **Settings** → **Resources** |

### Windows

| Masalah | Solusi |
| ------- | ------ |
| `WSL 2 installation is incomplete` | Instal WSL 2 kernel update: [https://aka.ms/wsl2kernel](https://aka.ms/wsl2kernel) |
| `Hardware assisted virtualization and data execution protection must be enabled in the BIOS` | Aktifkan VT-x/AMD-V di BIOS |
| Docker Desktop gagal start | Pastikan Hyper-V atau WSL 2 sudah diaktifkan dan komputer sudah di-restart |
| `docker: command not found` di WSL | Aktifkan integrasi WSL di **Settings** → **Resources** → **WSL Integration** |
| Konflik dengan VirtualBox | VirtualBox versi lama tidak kompatibel dengan Hyper-V; update ke VirtualBox 6.0+ |

---

## Referensi

- 📖 [Dokumentasi Resmi Docker](https://docs.docker.com/)
- 📖 [Docker Engine - Install](https://docs.docker.com/engine/install/)
- 📖 [Docker Desktop - macOS](https://docs.docker.com/desktop/setup/install/mac-install/)
- 📖 [Docker Desktop - Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
- 📖 [Post-installation steps for Linux](https://docs.docker.com/engine/install/linux-postinstall/)
- 📖 [WSL 2 Documentation](https://learn.microsoft.com/en-us/windows/wsl/)

---

> 📅 **Terakhir diperbarui:** 10 Februari 2026
