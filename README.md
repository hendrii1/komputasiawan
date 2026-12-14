# Automasi CI/CD Jenkins, Ngrok & Docker — Komputasi Awan (Modul 3)

**Pengembang:**
- Muhammad Hendri Adi Fardana (`1204220127`)
- S1 Sistem Informasi — Telkom University Surabaya

---

## Ringkasan

Implementasi alur CI/CD dan *containerization* untuk aplikasi web Laravel sistem pendataan karyawan CV. Ones Group (nama depan, nama belakang, tanggal lahir, posisi/jabatan, CV, dan *chart* jumlah SDM per posisi) menggunakan GitHub, Jenkins, Ngrok, dan Docker.

## Poin Utama

- **Git & Repository:** *Push* perubahan ke *branch* `master` pada repositori GitHub (`hendrii1/komputasiawan` / `komputasiawan_tubes`).
- **CI/CD & Webhook:** Integrasi GitHub ke Jenkins (`Jenkins 2.462.2`) lewat *webhook* (`push` & `pull request`) dengan ekspos URL publik Ngrok.
- **Docker:** Menjalankan *container* `brave_dirac` (`ones_group:latest`) dengan PHP-FPM aktif.

## Penggunaan Singkat

1. *Push* kode ke *branch* `master` di repositori GitHub.
2. Atur *webhook* di GitHub mengarah ke URL publik Ngrok untuk memicu *build* Jenkins.
3. Jalankan *container* Docker (`brave_dirac` / `ones_group:latest`) dan pantau statusnya.