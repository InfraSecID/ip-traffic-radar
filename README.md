# IP Traffic Radar

<p align="center">
  <strong>Network traffic monitoring dashboard for Grafana, Prometheus, and Node Exporter</strong>
</p>

<p align="center">
  <a href="#english"><img src="https://img.shields.io/badge/English-Documentation-blue" alt="English"></a>
  <a href="#bahasa-indonesia"><img src="https://img.shields.io/badge/Bahasa-Indonesia-red" alt="Bahasa Indonesia"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Grafana-10%2B-F46800?logo=grafana&logoColor=white" alt="Grafana">
  <img src="https://img.shields.io/badge/Prometheus-Latest-E6522C?logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/Node_Exporter-Latest-blue" alt="Node Exporter">
  <img src="https://img.shields.io/badge/Docker_Compose-Ready-2496ED?logo=docker&logoColor=white" alt="Docker Compose">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License">
</p>

---

# English

## Overview

**IP Traffic Radar** is a lightweight network monitoring stack for Docker environments. It collects host network metrics with Node Exporter, stores them in Prometheus, and visualizes inbound traffic, outbound traffic, packet drops, network errors, and interface usage in Grafana.

The repository includes a ready-to-import Grafana dashboard and an automated provisioning configuration for Prometheus and Grafana.

## Features

- Real-time inbound and outbound network traffic monitoring
- Packet drop and network error detection
- Top-5 network interfaces by receive traffic
- Grafana dashboard with dynamic instance and interface filters
- Automatic Prometheus datasource provisioning
- Automatic Grafana dashboard provisioning
- Basic Grafana security checks through `test-vulnerability.sh`
- Docker Compose setup for quick deployment

## Architecture

```text
+----------------+       scrape :9100       +-------------+       query        +---------+
| Node Exporter  | ----------------------> | Prometheus | <----------------> | Grafana |
| host metrics   |                          | time-series|                    | UI      |
+----------------+                          | database   |                    +---------+
      ^                                     +-------------+                         ^
      |                                           ^                                |
 Network interfaces                              YAML config                    Browser
```

1. Node Exporter exposes host and network metrics on port `9100`.
2. Prometheus scrapes Node Exporter every 15 seconds by default.
3. Grafana queries Prometheus and renders the IP Traffic Radar dashboard.

## Repository Structure

```text
.
├── docker-compose.yml              Docker services and volumes
├── prometheus.yml                  Prometheus scrape configuration
├── grafana-dashboard.json          Grafana dashboard definition
├── test-vulnerability.sh           Basic Grafana security test script
├── .env                            Grafana credential variables
└── provisioning/
    ├── datasources/datasource.yml  Automatic Prometheus datasource
    └── dashboards/dashboard.yml    Automatic dashboard provider
```

## Requirements

- Docker Engine 20 or newer
- Docker Compose v2 (`docker compose`) or Docker Compose v1 (`docker-compose`)
- `curl`
- `bash`
- `jq` is optional for formatted JSON parsing in the security test script

Verify Docker:

```bash
docker --version
docker compose version
curl --version
```

## Quick Start

```bash
git clone https://github.com/InfraSecID/ip-traffic-radar.git
cd ip-traffic-radar
docker compose up -d
```

If Compose v1 is installed:

```bash
docker-compose up -d
```

Wait approximately 30 seconds for the services and the initial scrape to become ready.

Open:

- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090
- Node Exporter metrics: http://localhost:9100/metrics

Default Grafana credentials:

- Username: `admin`
- Password: `admin`

> **Security warning:** Change the default password immediately. The default configuration is intended for local or laboratory use.

## Configuration

Grafana credentials can be configured with environment variables in `.env`:

```env
GF_SECURITY_ADMIN_USER=admin
GF_SECURITY_ADMIN_PASSWORD=change-this-password
```

Apply configuration changes:

```bash
docker compose up -d --force-recreate grafana
```

## Dashboard Import

The dashboard is provisioned automatically. Grafana loads `grafana-dashboard.json` and the Prometheus datasource when the containers start.

To import manually:

1. Open `http://localhost:3000`.
2. Select **Dashboards** → **New** → **Import**.
3. Upload `grafana-dashboard.json`.
4. Select the **Prometheus** datasource.
5. Select **Import**.

API import example:

```bash
curl -u admin:admin -H "Content-Type: application/json" \
  -d '{"dashboard": '"$(cat grafana-dashboard.json)"', "overwrite": true}' \
  http://localhost:3000/api/dashboards/db
```

If the password has changed, replace `admin:admin` with the updated credentials.

## Metrics and PromQL

| Panel | Metric | PromQL |
|---|---|---|
| Inbound Traffic | `node_network_receive_bytes_total` | `rate(...[5m]) * 8 / 1000000` |
| Outbound Traffic | `node_network_transmit_bytes_total` | `rate(...[5m]) * 8 / 1000000` |
| Packet Drops | `node_network_receive_drop_total` | `sum(rate(...[5m]))` |
| Top Interfaces | `node_network_receive_bytes_total` | `topk(5, rate(...[5m]))` |
| Network Errors | Receive and transmit error counters | `rate(receive_errors[5m]) + rate(transmit_errors[5m])` |

- `rate()` converts counter growth into events or bytes per second.
- `* 8 / 1000000` converts bytes per second into Mbps.
- Grafana variables `$instance` and `$device` provide dynamic filtering.

## Security Check

Give the script execute permission:

```bash
chmod +x test-vulnerability.sh
```

Run it against the local Grafana instance:

```bash
./test-vulnerability.sh http://localhost:3000
```

If no URL is supplied, the script uses `http://localhost:3000`.

The script checks:

- Grafana health and version
- Anonymous access
- Public dashboard exposure
- JSON parsing fallback when `jq` is unavailable

Status meanings:

- `[PASS]` — check met expectations
- `[FAIL]` — risky condition found
- `[WARN]` — inconclusive result requiring manual review

Exit code `0` means no failures were found. Exit code `1` means at least one failure occurred or a prerequisite was unavailable.

## Troubleshooting

### Dashboard has no data

1. Open `http://localhost:9090/targets` and verify that `node-exporter` is `UP`.
2. In Grafana, open **Connections** → **Data sources** → **Prometheus** → **Save & test**.
3. Wait at least 15–30 seconds for a new scrape.
4. Confirm that the Grafana time range includes recent data.

### Port conflict

Change the host port in `docker-compose.yml`:

```yaml
ports:
  - "3001:3000" # Access Grafana at localhost:3001
```

### Anonymous access is enabled

Set:

```yaml
GF_AUTH_ANONYMOUS_ENABLED=false
```

Then recreate Grafana:

```bash
docker compose up -d --force-recreate grafana
```

### Prometheus cannot scrape Node Exporter

Verify that all services use the `radar-net` network and that the target is:

```text
node-exporter:9100
```

### Docker permission denied

Add the current user to the Docker group:

```bash
sudo usermod -aG docker "$USER"
newgrp docker
```

## Stop the Stack

```bash
docker compose down
```

Remove containers and stored volumes:

```bash
docker compose down -v
```

## Security Notes

- Change the default Grafana password.
- Keep ports `3000`, `9090`, and `9100` behind a firewall unless public access is intentional.
- Do not commit production credentials.
- Use HTTPS and an authentication proxy for Internet-facing deployments.
- Update container images regularly:

```bash
docker compose pull
docker compose up -d
```

The included script is a basic security check, not a substitute for a complete security audit.

---

# Bahasa Indonesia

## Gambaran Umum

**IP Traffic Radar** adalah paket monitoring jaringan ringan untuk lingkungan Docker. Aplikasi ini mengumpulkan metrik jaringan host melalui Node Exporter, menyimpannya di Prometheus, lalu menampilkannya di Grafana sebagai traffic masuk, traffic keluar, packet drop, network error, dan penggunaan interface.

Repositori ini sudah menyediakan dashboard Grafana yang siap diimpor serta konfigurasi provisioning otomatis untuk Prometheus dan Grafana.

## Fitur Utama

- Monitoring trafik jaringan masuk dan keluar secara real-time
- Deteksi packet drop dan network error
- Lima interface teratas berdasarkan trafik masuk
- Dashboard Grafana dengan filter instance dan interface dinamis
- Provisioning datasource Prometheus otomatis
- Provisioning dashboard Grafana otomatis
- Pemeriksaan keamanan dasar Grafana melalui `test-vulnerability.sh`
- Penyebaran cepat menggunakan Docker Compose

## Arsitektur

```text
+----------------+       scrape :9100       +-------------+       query        +---------+
| Node Exporter  | ----------------------> | Prometheus | <----------------> | Grafana |
| metrik host    |                          | database    |                    | UI      |
+----------------+                          | time-series |                    +---------+
      ^                                     +-------------+                         ^
      |                                           ^                                |
 interface jaringan                        konfigurasi YAML                    Browser
```

1. Node Exporter mengekspos metrik host dan jaringan pada port `9100`.
2. Prometheus melakukan scrape Node Exporter setiap 15 detik secara default.
3. Grafana mengambil data dari Prometheus dan menampilkan dashboard IP Traffic Radar.

## Struktur Repositori

```text
.
├── docker-compose.yml              Konfigurasi service dan volume Docker
├── prometheus.yml                  Konfigurasi scrape Prometheus
├── grafana-dashboard.json          Definisi dashboard Grafana
├── test-vulnerability.sh           Skrip uji keamanan dasar Grafana
├── .env                            Variabel kredensial Grafana
└── provisioning/
    ├── datasources/datasource.yml  Datasource Prometheus otomatis
    └── dashboards/dashboard.yml    Penyedia dashboard otomatis
```

## Prasyarat

- Docker Engine versi 20 atau lebih baru
- Docker Compose v2 (`docker compose`) atau Docker Compose v1 (`docker-compose`)
- `curl`
- `bash`
- `jq` bersifat opsional untuk parsing JSON yang lebih rapi pada skrip uji keamanan

Periksa instalasi Docker:

```bash
docker --version
docker compose version
curl --version
```

## Cara Menjalankan Cepat

```bash
git clone https://github.com/InfraSecID/ip-traffic-radar.git
cd ip-traffic-radar
docker compose up -d
```

Jika masih menggunakan Compose v1:

```bash
docker-compose up -d
```

Tunggu sekitar 30 detik agar service dan scrape pertama siap.

Buka:

- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090
- Metrik Node Exporter: http://localhost:9100/metrics

Kredensial default Grafana:

- Username: `admin`
- Password: `admin`

> **Peringatan keamanan:** Segera ganti password default. Konfigurasi bawaan ditujukan untuk penggunaan lokal atau lab.

## Konfigurasi

Kredensial Grafana dapat diatur melalui variabel environment pada `.env`:

```env
GF_SECURITY_ADMIN_USER=admin
GF_SECURITY_ADMIN_PASSWORD=ubah-password-anda
```

Terapkan perubahan konfigurasi:

```bash
docker compose up -d --force-recreate grafana
```

Jangan commit kredensial produksi ke repositori Git.

## Import Dashboard

Dashboard diprovisioning secara otomatis. Grafana memuat `grafana-dashboard.json` dan datasource Prometheus saat container dimulai.

Untuk import manual:

1. Buka `http://localhost:3000`.
2. Pilih **Dashboards** → **New** → **Import**.
3. Upload `grafana-dashboard.json`.
4. Pilih datasource **Prometheus**.
5. Pilih **Import**.

Contoh import melalui API:

```bash
curl -u admin:admin -H "Content-Type: application/json" \
  -d '{"dashboard": '"$(cat grafana-dashboard.json)"', "overwrite": true}' \
  http://localhost:3000/api/dashboards/db
```

Jika password sudah diganti, ubah `admin:admin` dengan kredensial yang baru.

## Metrik dan PromQL

| Panel | Metrik | PromQL |
|---|---|---|
| Trafik Masuk | `node_network_receive_bytes_total` | `rate(...[5m]) * 8 / 1000000` |
| Trafik Keluar | `node_network_transmit_bytes_total` | `rate(...[5m]) * 8 / 1000000` |
| Packet Drop | `node_network_receive_drop_total` | `sum(rate(...[5m]))` |
| Interface Teratas | `node_network_receive_bytes_total` | `topk(5, rate(...[5m]))` |
| Network Error | Counter error receive dan transmit | `rate(receive_errors[5m]) + rate(transmit_errors[5m])` |

- `rate()` mengubah pertumbuhan counter menjadi byte atau event per detik.
- `* 8 / 1000000` mengubah byte per detik menjadi Mbps.
- Variabel Grafana `$instance` dan `$device` digunakan untuk filter dinamis.

## Uji Keamanan

Berikan izin eksekusi pada skrip:

```bash
chmod +x test-vulnerability.sh
```

Jalankan terhadap instance Grafana lokal:

```bash
./test-vulnerability.sh http://localhost:3000
```

Jika URL tidak diberikan, skrip menggunakan `http://localhost:3000`.

Skrip memeriksa:

- Kesehatan dan versi Grafana
- Anonymous access
- Eksposur public dashboard
- Fallback parsing JSON jika `jq` tidak tersedia

Arti status:

- `[PASS]` — pemeriksaan sesuai harapan
- `[FAIL]` — ditemukan kondisi berisiko
- `[WARN]` — hasil tidak konklusif dan perlu verifikasi manual

Exit code `0` berarti tidak ada kegagalan. Exit code `1` berarti ada kegagalan atau prasyarat tidak tersedia.

## Pemecahan Masalah

### Dashboard tidak menampilkan data

1. Buka `http://localhost:9090/targets` dan pastikan target `node-exporter` berstatus `UP`.
2. Di Grafana, buka **Connections** → **Data sources** → **Prometheus** → **Save & test**.
3. Tunggu minimal 15–30 detik untuk proses scrape berikutnya.
4. Pastikan rentang waktu Grafana mencakup data terbaru.

### Port sudah digunakan

Ubah port host pada `docker-compose.yml`:

```yaml
ports:
  - "3001:3000" # Grafana dapat diakses melalui localhost:3001
```

### Anonymous access aktif

Atur:

```yaml
GF_AUTH_ANONYMOUS_ENABLED=false
```

Kemudian buat ulang container Grafana:

```bash
docker compose up -d --force-recreate grafana
```

### Prometheus tidak dapat melakukan scrape Node Exporter

Pastikan seluruh service menggunakan network `radar-net` dan target-nya:

```text
node-exporter:9100
```

### Docker permission denied

Tambahkan user saat ini ke grup Docker:

```bash
sudo usermod -aG docker "$USER"
newgrp docker
```

## Menghentikan Stack

```bash
docker compose down
```

Untuk menghapus container dan volume penyimpanan:

```bash
docker compose down -v
```

## Catatan Keamanan

- Segera ganti password default Grafana.
- Batasi port `3000`, `9090`, dan `9100` dengan firewall jika tidak diperlukan dari luar.
- Jangan commit kredensial produksi ke repositori.
- Gunakan HTTPS dan authentication proxy untuk deployment yang dapat diakses melalui Internet.
- Perbarui image container secara berkala:

```bash
docker compose pull
docker compose up -d
```

Skrip yang disertakan merupakan pemeriksaan keamanan dasar, bukan pengganti audit keamanan menyeluruh.

---

## License / Lisensi

This project is licensed under the MIT License. / Proyek ini dilisensikan di bawah Lisensi MIT.
