# IP Traffic Radar

![Grafana](https://img.shields.io/badge/Grafana-10%2B-F46800?logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Latest-E6522C?logo=prometheus&logoColor=white)
![Node Exporter](https://img.shields.io/badge/Node_Exporter-Latest-blue)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-Ready-2496ED?logo=docker&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

Dashboard monitoring trafik jaringan berbasis **Grafana + Prometheus + Node Exporter** untuk memantau inbound/outbound traffic, packet drop, error, dan top interface secara real-time.

---

## Deskripsi Singkat

**IP Traffic Radar** adalah paket monitoring ringan yang dapat dijalankan dengan Docker Compose. Proyek ini mengumpulkan metrik jaringan dari host melalui Node Exporter, menyimpannya di Prometheus, lalu memvisualisasikannya di Grafana melalui dashboard siap pakai.

Proyek ini juga menyertakan script `test-vulnerability.sh` untuk melakukan pengecekan dasar konfigurasi keamanan Grafana (versi/health, anonymous access, dan eksposur public dashboard).

---

## Fitur Utama

- **Monitoring trafik real-time**: inbound & outbound dalam Mbps.
- **Deteksi anomali dasar**: panel packet drop dan network error.
- **Top interfaces**: tabel 5 interface dengan trafik masuk tertinggi.
- **Dashboard siap impor**: file `grafana-dashboard.json` valid (Grafana 10+, schemaVersion 39).
- **Provisioning otomatis**: datasource Prometheus dan dashboard diprovisioning saat container Grafana start.
- **Security check script**: `test-vulnerability.sh` dengan output `[PASS]/[FAIL]/[WARN]`, retry, dan fallback tanpa `jq`.
- **Mudah dijalankan**: cukup `docker compose up -d`.

---

## Arsitektur

```text
+-------------------+       scrape (9100)       +-------------------+       query        +-------------------+
|   Node Exporter   |  --------------------->   |    Prometheus     |  <-------------->  |      Grafana      |
|  (host metrics)   |                           | (TSDB & scrape)   |                   |   (dashboard)     |
+-------------------+                           +-------------------+                   +-------------------+
         ^                                                ^                                      ^
         |                                                |                                      |
     Network NICs                                   prometheus.yml                          Browser User
                                                  (scrape config)                     http://localhost:3000
```

Alur data:
1. **Node Exporter** mengekspos metrik host (termasuk metrik jaringan) di port `9100`.
2. **Prometheus** melakukan scrape metrik secara berkala (default 15 detik).
3. **Grafana** membaca data dari Prometheus dan menampilkan dashboard **IP Traffic Radar**.

---

## Prasyarat

Pastikan perangkat lunak berikut terpasang:

- [Docker](https://docs.docker.com/get-docker/) (Engine 20+ direkomendasikan)
- [Docker Compose](https://docs.docker.com/compose/) (plugin `docker compose` atau `docker-compose`)
- `curl` (untuk health check & script uji)
- `jq` (opsional, untuk parsing JSON yang lebih rapi di script uji)
- `bash` (untuk menjalankan `test-vulnerability.sh`)

Cek cepat:

```bash
docker --version
docker compose version   # atau: docker-compose --version
curl --version
jq --version             # opsional
```

---

## Cara Menjalankan

1. **Clone repositori dan masuk ke folder proyek**
   ```bash
   git clone <URL_REPOSITORI_ANDA> ip-traffic-radar
   cd ip-traffic-radar
   ```
   *(Jika folder `ip-traffic-radar` sudah tersedia secara lokal, langsung jalankan `cd ip-traffic-radar`.)*

2. **Jalankan semua service**
   ```bash
   docker compose up -d
   ```
   > Jika mesin Anda masih menggunakan Compose v1, gunakan: `docker-compose up -d`

3. **Tunggu ±30 detik** agar Prometheus dan Grafana siap serta scrape pertama selesai.
   ```bash
   sleep 30
   ```

4. **Akses layanan**
   - Grafana: http://localhost:3000
   - Prometheus: http://localhost:9090
   - Node Exporter metrics: http://localhost:9100/metrics

5. **Login Grafana (default)**
   - Username: `admin`
   - Password: `admin`

   > ⚠️ **Peringatan Keamanan:** Kredensial default (`admin/admin`) hanya untuk penggunaan lokal/testing. **Segera ganti password** saat pertama login atau melalui environment variable sebelum deploy.

6. **Hentikan layanan (opsional)**
   ```bash
   docker compose down
   ```
   Untuk menghapus data volume juga:
   ```bash
   docker compose down -v
   ```

---

## Cara Import Dashboard

Dashboard sudah diprovisioning otomatis, tetapi Anda juga bisa mengimpor manual.

### Opsi A — Provisioning Otomatis (Default)

Saat `docker compose up -d` dijalankan, Grafana akan otomatis:
- Memuat datasource Prometheus dari `provisioning/datasources/datasource.yml`
- Memuat provider dashboard dari `provisioning/dashboards/dashboard.yml`
- Membaca dashboard dari `grafana-dashboard.json`

Buka Grafana → **Dashboards** → **IP Traffic Radar**.

### Opsi B — Import Manual via UI

1. Login ke Grafana di `http://localhost:3000`.
2. Buka menu **Dashboards** → **New** → **Import**.
3. Klik **Upload dashboard JSON file** dan pilih `grafana-dashboard.json`.
4. Pada bagian datasource, pilih **Prometheus**.
5. Klik **Import**.

### Opsi C — Import Manual via API (curl)

```bash
curl -u admin:admin -H "Content-Type: application/json" \
  -d "{\"dashboard\": $(cat grafana-dashboard.json), \"overwrite\": true}" \
  http://localhost:3000/api/dashboards/db
```

> Catatan: Jika password sudah diganti, sesuaikan kredensial `admin:admin`.

---

## Penjelasan Query & Metrik

| Panel | Metrik / Sumber | Fungsi | Query PromQL |
|---|---|---|---|
| Inbound Traffic (Mbps) | `node_network_receive_bytes_total` | Menghitung laju byte masuk per detik, dikonversi ke Mbps | `rate(node_network_receive_bytes_total{instance=~"$instance",device=~"$device"}[5m]) * 8 / 1000000` |
| Outbound Traffic (Mbps) | `node_network_transmit_bytes_total` | Menghitung laju byte keluar per detik, dikonversi ke Mbps | `rate(node_network_transmit_bytes_total{instance=~"$instance",device=~"$device"}[5m]) * 8 / 1000000` |
| Total Packet Drop (5m) | `node_network_receive_drop_total` | Menampilkan laju packet drop masuk (paket/detik) sebagai indikator masalah jaringan | `sum(rate(node_network_receive_drop_total{instance=~"$instance"}[5m]))` |
| Top Interfaces by Traffic | `node_network_receive_bytes_total` | Menampilkan 5 interface dengan trafik masuk tertinggi | `topk(5, rate(node_network_receive_bytes_total{instance=~"$instance"}[5m]) * 8 / 1000000)` |
| Network Errors | `node_network_receive_errs_total`, `node_network_transmit_errs_total` | Menggabungkan laju error receive & transmit untuk mendeteksi masalah interface | `rate(node_network_receive_errs_total{instance=~"$instance",device=~"$device"}[5m]) + rate(node_network_transmit_errs_total{instance=~"$instance",device=~"$device"}[5m])` |

### Catatan tentang Query
- `rate(...[5m])` menghitung laju per detik berdasarkan window 5 menit (lebih halus & tahan spike sesaat).
- Konversi bytes/s ke Mbps: `* 8 / 1000000`.
- Variabel `$instance` dan `$device` memungkinkan filter dinamis dari UI Grafana.
- Untuk packet drop, dashboard menggunakan `sum(...)` agar menampilkan total agregat (mudah dipantau sebagai health indicator).

---

## Cara Menjalankan Uji Vulnerability

Script `test-vulnerability.sh` melakukan pengecekan dasar (bukan penetration test penuh):

1. **Beri izin eksekusi**
   ```bash
   chmod +x test-vulnerability.sh
   ```

2. **Jalankan script**
   ```bash
   ./test-vulnerability.sh http://localhost:3000
   ```
   Jika argumen URL tidak diberikan, default target adalah `http://localhost:3000`.

3. **Contoh saat Grafana belum siap**: script akan otomatis retry hingga 10 kali (delay 3 detik).

---

## Interpretasi Output Uji

Script mengeluarkan status berikut:

- **`[PASS]`** — Pemeriksaan aman/sesuai harapan.
- **`[FAIL]`** — Ditemukan kondisi berisiko yang perlu diperbaiki.
- **`[WARN]`** — Hasil tidak konklusif / butuh verifikasi manual (bukan langsung dianggap gagal).

### Arti tiap test

| Test | PASS | FAIL | WARN | Tindakan |
|---|---|---|---|---|
| Test 1: Grafana Version / Health | Endpoint `/api/health` merespons dan versi terbaca | - (tidak FAIL, tapi script akan exit jika Grafana tidak reachable) | Versi tidak bisa diparse | Pastikan versi Grafana terbaru & bebas CVE |
| Test 2: Anonymous Access | HTTP `401/403` (akses anonim ditolak) | HTTP `200` (akses anonim terbuka) | HTTP `404` atau status tak terduga | Set `GF_AUTH_ANONYMOUS_ENABLED=false`, restart container |
| Test 3: Public Dashboard Exposure | HTTP `401/403` atau list kosong | HTTP `200` dan ada item public dashboard | HTTP `404` / struktur respons tidak dikenali | Tinjau pengaturan public dashboard di Grafana |

### Exit Code
- `0` = tidak ada `FAIL` (boleh ada `WARN`)
- `1` = ada minimal satu `FAIL`, atau prasyarat gagal (mis. `curl` tidak ada / Grafana tidak reachable)

---

## Troubleshooting

### 1. Container tidak jalan / langsung exit
**Gejala:** `docker compose ps` menunjukkan status `Exit` atau restart loop.  
**Periksa:**
```bash
docker compose ps
docker compose logs --tail=100 prometheus
docker compose logs --tail=100 grafana
docker compose logs --tail=100 node-exporter
```
**Solusi umum:** perbaiki error konfigurasi pada `prometheus.yml` atau pastikan file mount ada.

### 2. Port bentrok (3000/9090/9100 sudah dipakai)
**Gejala:** error `bind: address already in use`.  
**Solusi:** ubah mapping port di `docker-compose.yml`, contoh:
```yaml
ports:
  - "3001:3000"   # Grafana diakses lewat localhost:3001
```
Lalu jalankan ulang `docker compose up -d`.

### 3. Dashboard kosong / "No data"
**Gejala:** panel tampil tapi tidak ada grafik.  
**Periksa:**
- Prometheus target UP: buka `http://localhost:9090/targets`
- Datasource Grafana terhubung: Grafana → Connections → Data sources → Prometheus → **Save & test**
- Tunggu minimal 1-2 interval scrape (15-30 detik)
- Pastikan range waktu dashboard mencakup data (default `Last 1 hour`)

**Penyebab umum:** Node Exporter tidak berjalan, atau nama target Prometheus salah.

### 4. `jq` tidak ditemukan saat menjalankan script
**Gejala:** muncul `[WARN] 'jq' not found...`  
**Dampak:** script tetap berjalan dengan fallback parsing berbasis `grep/sed`.  
**Solusi (opsional):**
```bash
# Debian/Ubuntu
sudo apt-get install -y jq
# macOS (Homebrew)
brew install jq
```

### 5. Anonymous access tidak sengaja aktif
**Gejala:** Test 2 menghasilkan `[FAIL]` (HTTP 200).  
**Solusi:**
- Pastikan env di `docker-compose.yml`:
  ```yaml
  - GF_AUTH_ANONYMOUS_ENABLED=false
  ```
- Terapkan ulang:
  ```bash
  docker compose up -d --force-recreate grafana
  ```
- Verifikasi ulang dengan `./test-vulnerability.sh`.

### 6. Prometheus tidak bisa scrape Node Exporter
**Gejala:** target `node-exporter` DOWN di Prometheus.  
**Periksa:** semua service berada di network Compose yang sama (`radar-net`) dan nama host target adalah `node-exporter:9100` (bukan `localhost`).

### 7. `permission denied` pada `/var/run/docker.sock`
**Gejala:** menjalankan `docker compose up -d` gagal dengan pesan `permission denied while trying to connect to the docker API at unix:///var/run/docker.sock`.  
**Solusi:** tambahkan user ke grup `docker` (lalu login ulang) atau jalankan dengan `sudo`:
```bash
sudo usermod -aG docker "$USER"
newgrp docker
```

---

## Catatan Keamanan

> ⚠️ **PENTING** — Konfigurasi default proyek ini ditujukan untuk lingkungan lokal/lab.

- **Ganti password default Grafana** (`admin/admin`) segera setelah pertama login.
- **Jangan aktifkan anonymous access** (`GF_AUTH_ANONYMOUS_ENABLED=false`) kecuali Anda benar-benar paham risikonya.
- **Batasi akses port** 3000/9090/9100 dengan firewall/security group (jangan buka ke publik tanpa kontrol).
- **Gunakan reverse proxy** (Nginx/Traefik/Caddy) jika perlu akses dari jaringan luar.
- **Aktifkan HTTPS/TLS** di reverse proxy atau langsung di Grafana untuk produksi.
- **Pertimbangkan autentikasi tambahan** (SSO/OAuth/LDAP) untuk lingkungan multi-user.
- **Update image secara berkala** untuk mendapatkan patch keamanan:
  ```bash
  docker compose pull
  docker compose up -d
  ```
- **Simpan secret di luar file yang di-commit**. Gunakan `.env` (jangan commit) atau secret manager untuk produksi.
- Script `test-vulnerability.sh` adalah **cek dasar**, bukan pengganti audit keamanan menyeluruh.

### Menggunakan `.env` untuk kredensial

Proyek ini menyertakan file `.env` untuk mengatur kredensial default Grafana (`GF_SECURITY_ADMIN_USER` dan `GF_SECURITY_ADMIN_PASSWORD`). Untuk lingkungan non-lokal:

1. Ubah nilai pada `.env` (jangan commit kredensial produksi ke git):
   ```env
   GF_SECURITY_ADMIN_USER=admin
   GF_SECURITY_ADMIN_PASSWORD=ubah_password_kuat_ini
   ```
2. Terapkan ulang container Grafana:
   ```bash
   docker compose up -d --force-recreate grafana
   ```

---

## Lisensi

Proyek ini dilisensikan di bawah **MIT License**.

```text
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
