<p align="center">
  <img src="https://ciputramitrahospital.id/images/logo.png" alt="Ciputra Mitra Hospital" width="200"/>
</p>

<h1 align="center">Ciputra Mitra Hospital</h1>

<p align="center">
  <strong>Care for Your Health and Happiness</strong>
</p>

<p align="center">
  <a href="https://ciputramitrahospital.id">Website</a> •
  <a href="https://github.com/ramaaanr/cmhb-docker-infrastructure">Infrastructure</a> •
  <a href="tel:+625116743999">Tel: (+62-511) 6743 999</a> •
  <a href="tel:+625116743911">Emergency: (+62-511) 6743 911</a>
</p>

---

## 🏥 Tentang Kami

**Ciputra Mitra Hospital** merupakan rumah sakit ketiga yang dibangun dan dimiliki oleh **Ciputra Healthcare** setelah Ciputra Hospital CitraRaya Tangerang dan Ciputra Hospital CitraGarden City Jakarta. Berdiri di atas tanah seluas 15.000 m² dengan luas bangunan ±22.800 m², mengusung tema **green hospital** dengan arsitektur modern.

Kami berkomitmen menggunakan **E-Medical Record (EMR)** — data dan informasi pasien dikelola secara elektronik dengan sistem keamanan terintegrasi, mendukung program **Paperless Hospital** di Indonesia.

---

## 🎯 Layanan Unggulan (Center of Excellence)

| Layanan | Deskripsi |
|---------|-----------|
| 🤰 **Maternal & Children Center** | Layanan ibu hamil, persalinan, dan perawatan anak |
| 🦴 **Traumatology Center** | Penanganan trauma dan cedera |
| ❤️ **Diagnostic Cardiac Center** | Prosedur kardiac minimal invasif |
| 🔬 **Minimal Invasive Surgery** | Urologi, laparoskopi, mata, THT |
| 🩺 **Executive Health Check Up** | Pemeriksaan kesehatan komprehensif |
| 🚑 **Emergency Center** | IGD modern, lengkap, dan cepat |

---

## 🖥️ Digital Health Platform

Kami membangun platform digital untuk mendukung layanan kesehatan modern:

### Aplikasi Web & Mobile

| Aplikasi | Subdomain | Deskripsi |
|----------|-----------|-----------|
| 🌐 **Main Portal** | [ciputramitrahospital.id](https://ciputramitrahospital.id) | Portal utama & patient portal |
| 👨‍⚕️ **Doctor App** | [doctor.ciputramitrahospital.id](https://doctor.ciputramitrahospital.id) | Platform dokter & jadwal praktek |
| 🏥 **MCU App** | [mcu.ciputramitrahospital.id](https://mcu.ciputramitrahospital.id) | Medical Check Up online booking |
| 👥 **Admin App** | [admin.ciputramitrahospital.id](https://admin.ciputramitrahospital.id) | Dashboard administrasi |
| 🔗 **Nexus App** | [nexus.ciputramitrahospital.id](https://nexus.ciputramitrahospital.id) | Portal integrasi multi-layanan |
| 📅 **Event App** | [event.ciputramitrahospital.id](https://event.ciputramitrahospital.id) | Event & seminar kesehatan |
| 📋 **Survey App** | [survey.ciputramitrahospital.id](https://survey.ciputramitrahospital.id) | Medsurvey & edukasi pasien |
| 🎫 **Antrian App** | [antrian.ciputramitrahospital.id](https://antrian.ciputramitrahospital.id) | Sistem antrian digital |
| 📱 **Client App** | [client.ciputramitrahospital.id](https://client.ciputramitrahospital.id) | Client-facing web (SSR) |
| 🔧 **Workorder** | [wo.ciputramitrahospital.id](https://wo.ciputramitrahospital.id) | Manajemen workorder internal |
| 💳 **Promotion Service** | — | Sistem promosi & booking MCU |

---

## 🛠️ Tech Stack

<p align="center">

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vue.js&logoColor=4FC08D)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-9D52FF?style=for-the-badge&logo=traefik&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72C48?style=for-the-badge&logo=minio&logoColor=white)

</p>

### Arsitektur Mikroservice

```
┌─────────────────────────────────────────────────────────────────────┐
│                     🌐 INTERNET                                      │
└────────────┬────────────────────────────────────────────────┬───────┘
             │                                                │
     ┌───────▼────────┐                              ┌────────▼───────┐
     │   Traefik      │                              │   Traefik      │
     │  (Staging)     │                              │  (Production)  │
     │  :80 / :443    │                              │  :80 / :443    │
     └───────┬────────┘                              └────────┬───────┘
             │                                                │
    ┌────────┴──────────────┐                    ┌────────────┴────────────┐
    │  Backend Services     │                    │   Backend Services      │
    │  (Laravel/FrankenPHP) │                    │  (Laravel/FrankenPHP)   │
    │  (Node.js/Fastify)    │                    │  (Node.js/Fastify)      │
    │                       │                    │                         │
    │  📊 29+ Services      │                    │  📊 29+ Services        │
    └────────┬──────────────┘                    └────────────┬────────────┘
             │                                                │
    ┌────────▼──────────────┐                    ┌────────────▼────────────┐
    │  🗄️ MySQL / PostgreSQL │                    │  🗄️ MySQL / PostgreSQL   │
    │  📦 MinIO (S3)        │                    │  📦 MinIO (S3)          │
    │  ⚡ Redis              │                    │  ⚡ Redis                │
    └───────────────────────┘                    └─────────────────────────┘
          STAGING                                    PRODUCTION
```

---

## 🌟 Kenapa Kami Memilih Microservices?

- **Scalability** — Service dapat di-scale secara independen sesuai kebutuhan
- **Isolation** — Database dan service terisolasi per domain bisnis
- **High Availability** — 2 replicas untuk service kritis di production
- **Security** — Internal network isolation, Docker Secrets, HSTS, rate limiting
- **Performance** — Traefik reverse proxy dengan connection pooling & caching

---

## 📊 Produksi & Infrastruktur

| Komponen | Detail |
|----------|--------|
| **Server** | Single-node Docker Swarm (srv1249824) |
| **Spec** | 4 CPUs / 15.63 GB RAM / 197 GB Disk |
| **Services** | 29+ microservices (Production + Staging) |
| **Ingress** | Traefik v2.11 (2 instances: staging & production) |
| **SSL** | Let's Encrypt (HTTP Challenge + Cloudflare DNS) |
| **Object Storage** | MinIO S3-compatible |
| **Backup** | Automated daily MySQL backup (14-day retention) |

---

## 🔗 Resource & Dokumentasi

| Resource | Link |
|----------|------|
| 🌐 Website | [ciputramitrahospital.id](https://ciputramitrahospital.id) |
| 💻 Infrastructure Repo | [github.com/ramaaanr/cmhb-docker-infrastructure](https://github.com/ramaaanr/cmhb-docker-infrastructure) |
| 📖 API Docs | `https://ciputramitrahospital.id/api/v1` |
| 🗄️ S3 Storage | `s3.ciputramitrahospital.id` |
| 📦 MinIO Console | `minio.ciputramitrahospital.id` |

---

## 📍 Lokasi

```
Jl. A. Yani Km. 7,8, Komp. CitraLand
Kel. Manarap Lama, Kec. Kertak Hanyar
Kab. Banjar, Kalimantan Selatan 70654
INDONESIA
```

---

## 🤝 Berkontribusi

Kami percaya pada kekuatan **open source** untuk memajukan kesehatan digital di Indonesia. Kami terbuka untuk kontribusi dari komunitas developer.

1. Fork repository yang relevan
2. Buat branch fitur (`git checkout -b fitur/nama-fitur`)
3. Commit perubahan (`git commit -m 'Tambahkan fitur xyz'`)
4. Push ke branch (`git push origin fitur/nama-fitur`)
5. Buka Pull Request

---

<p align="center">
  <em>Motto: <strong>"Care for Your Health and Happiness"</strong></em>
</p>

<p align="center">
  <sub>Dibangun dengan ❤️ oleh DevCMHB Team</sub>
</p>
