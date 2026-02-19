# Backend Intern Challenge

Repository ini berisi hasil pengerjaan technical test backend intern. Arsitektur dibangun dengan pendekatan *event-driven* menggunakan protokol MQTT untuk penyerapan data sensor, dan REST API untuk penyajian data ke *frontend*.

## Tech Stack
- **Node.js** (Core backend)
- **aedes & net** (Standalone MQTT Broker lokal)
- **mqtt** (MQTT Client untuk Pub/Sub)
- **@influxdata/influxdb-client** (SDK InfluxDB v2)
- **express & cors** (REST API)
- **InfluxDB v2** (Time-Series Database)

## Arsitektur & Skema Database
Sistem terdiri dari 4 komponen modular yang berjalan secara asinkron:
1. **Broker (`broker.js`)**: Pusat lalu lintas pesan MQTT (Port 1883).
2. **Publisher (`publisher.js`)**: Simulator sensor panel yang mengirim payload JSON setiap 60 detik.
3. **Subscriber (`subscriber.js`)**: Worker backend yang mendengarkan topik `DATA/PM/+` dan melakukan *write* ke database.
4. **REST API (`server.js`)**: Endpoint Express.js untuk di-consume oleh frontend (Port 3000).

**Catatan Skema Database:**
Karena sistem ini menggunakan InfluxDB yang merupakan *Time-Series Database* (NoSQL), proyek ini tidak menggunakan *Entity Relationship Diagram* (ERD) relasional. Struktur penyimpanannya dimodelkan sebagai berikut:
- **Bucket**: `energy_data`
- **Measurement**: `energy_monitoring`
- **Tag (Indexed)**: `pmCode` (Identifier panel, misal: PANEL_LANTAI_1)
- **Fields (Unindexed)**: `voltage`, `arus`, `power_kw`, `energy_kwh`

## Persiapan 
1. Pastikan **InfluxDB v2** sudah terinstall dan service-nya berjalan di lokal (`http://localhost:8086`).
2. Buat Organization  misal:(`Ravelware`) dan Bucket (`energy_data`) di InfluxDB.
3. Generate API Token InfluxDB dengan akses Read/Write.

## Cara Menjalankan 
1. Extract folder project, lalu buka terminal di dalam folder tersebut.
2. Jalankan perintah install dependensi:
   ```bash
   npm install
3. PENTING: Buka file subscriber.js dan server.js. Ganti nilai variabel token dengan API Token InfluxDB Anda yang baru di-generate.
4. Jalankan sistem secara berurutan menggunakan 4 terminal terpisah untuk mencegah data loss saat inisiasi:

- **Terminal 1**: node broker.js
- **Terminal 2**: node subscriber.js
- **Terminal 3**: node publisher.js
- **Terminal 4**: node server.js

## REST API END POINTS
1. GET /api/realtime: Mengambil metrik terakhir dari setiap panel
2. GET /api/today: Menghitung pemakaian listrik hari ini
3. GET /api/summary: Data untuk grafik bulanan dalam 1 tahun.