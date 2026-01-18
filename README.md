Tutorial Git Push di Arch Linux (Lengkap)
Dokumen ini berisi panduan lengkap menggunakan Git untuk melakukan push project dari Arch Linux ke GitHub, dengan penjelasan tiap langkah.
0. Prasyarat
- Arch Linux terpasang
- Akun GitHub aktif
- Git sudah terinstall

Cek Git:
git --version

Install Git jika belum ada:
sudo pacman -S git
1. Konfigurasi Identitas Git (Sekali Saja)
Git perlu mengetahui identitas pembuat commit.

Perintah:
git config --global user.name "USERNAME_GITHUB"
git config --global user.email "EMAIL_GITHUB"

Cek konfigurasi:
git config --global --list
2. Buat Repository di GitHub (Singkat)
1. Buat repository baru di GitHub
2. Salin link repository (HTTPS)

Contoh:
https://github.com/USERNAME/git-try.git
3. Siapkan Folder Project di Arch Linux
Masuk ke folder kerja dan buat project:

cd ~/Documents
mkdir code
cd code

Buat file contoh:
touch main.py
nano main.py
4. Inisialisasi Repository Git
Perintah:
git init

Penjelasan:
Mengubah folder menjadi repository Git.
5. Gunakan Branch main
Perintah:
git branch -m main

Penjelasan:
Menyesuaikan branch dengan standar GitHub.
6. Tambahkan File ke Staging Area
Perintah:
git add .

Cek status:
git status
7. Commit Perubahan
Perintah:
git commit -m "initial commit"

Penjelasan:
Menyimpan snapshot perubahan.
8. Hubungkan Repo Lokal ke GitHub
Perintah:
git remote add origin https://github.com/USERNAME/git-try.git

Cek remote:
git remote -v
9. Push ke GitHub
Perintah:
git push -u origin main

Login:
- Username: username GitHub
- Password: Personal Access Token (PAT)
10. Workflow Harian
git status
git add .
git commit -m "pesan perubahan"
git push
