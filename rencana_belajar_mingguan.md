# 🗺️ Rencana Belajar Mingguan — Spatial Data Engineer

**Untuk:** Novandi Resya Riandika
**Durasi:** 36 minggu + 1 minggu persiapan (21 Des 2026 – 12 Sep 2027)
**Beban:** ± 8–10 jam/minggu (bisa dijalani sambil tetap bekerja penuh waktu)

---

## ⏱️ Ritme Mingguan

| Hari | Durasi | Aktivitas |
|---|---|---|
| Senin – Kamis | 1 jam/hari | Teori: baca, tonton, latihan kecil |
| Sabtu | 3–4 jam | Praktik dan proyek |
| Minggu | 1 jam | Review dan tulis catatan belajar (`notes/` di GitHub atau blog) |

> [!IMPORTANT]
> **Aturan "Pahami Dulu, Baru Pakai AI"**
> 1. **Fase 1–2:** tulis SQL/kode sendiri dulu, baru minta AI me-review. Pakai AI sebagai *tutor* ("jelaskan kenapa…"), bukan *generator*.
> 2. **Fase 3–5:** AI boleh dipakai untuk mempercepat, tapi setiap output wajib bisa kamu jelaskan baris per baris.
> 3. Tiap minggu, tulis 1 paragraf: *"Apa yang aku pahami minggu ini, dan apa yang AI sering salah soal topik ini?"*

> [!TIP]
> **Minggu buffer:** Ramadan dan Lebaran 2027 jatuh sekitar Februari–Maret. Kalau ada minggu yang terlewat, **geser jadwalnya, jangan dipadatkan.** Konsistensi lebih penting daripada kecepatan.

---

## 🔧 Fase 0 — Persiapan (21 Des 2026 – 3 Jan 2027)

Santai saja, karena bertepatan dengan libur akhir tahun.

- [ ] Install **WSL2 + Docker Desktop** (atau Docker di Linux VM)
- [ ] Buat repo GitHub `spatial-data-engineering-journey` berisi folder `notes/`, `projects/`, `sql/`
- [ ] Jalankan PostgreSQL + PostGIS via Docker (`postgis/postgis` image)
- [ ] Install **psql**, DBeaver, QGIS (sudah ada), dan Python env (`uv` atau `conda`)
- [ ] Download data latihan: OSM Indonesia (Geofabrik), batas administrasi, dan data sintetis yang kamu buat sendiri
- [ ] Mulai baca *Designing Data-Intensive Applications* (DDIA), cukup 1 bab per 2 minggu sepanjang program

---

## 🧱 Fase 1 — Fondasi Database & PostGIS (Minggu 1–8 · 4 Jan – 28 Feb)

**Tujuan:** benar-benar paham *kenapa* sebuah query spasial cepat atau lambat, dan *kenapa* hasilnya bisa salah.

| Mg | Tanggal | Topik | Teori | Praktik Sabtu | Output |
|---|---|---|---|---|---|
| 1 | 4–10 Jan | **SQL lanjutan** | Window function, CTE, CTE rekursif, `LATERAL` | 15 soal SQL dengan data kebun sintetis (ranking produksi per blok, running total) | `sql/week01.sql` |
| 2 | 11–17 Jan | **Internal PostgreSQL** | MVCC, VACUUM, WAL, page/TOAST (geometri besar) | Amati bloat tabel setelah update massal, lalu bandingkan dengan konsep versioning ArcSDE | Catatan: *MVCC vs ArcSDE versioning* |
| 3 | 18–24 Jan | **Spatial index** | R-tree, GiST, SP-GiST, BRIN; perbandingan dengan MSSQL grid index | `EXPLAIN (ANALYZE, BUFFERS)` pada query dengan dan tanpa index | Tabel perbandingan waktu query |
| 4 | 25–31 Jan | **Geometri komputasional** | DE-9IM, `ST_Intersects` vs `ST_Covers` vs `ST_Within`, validitas, presisi | Buat poligon rusak (self-intersect, bowtie), perbaiki dengan `ST_MakeValid`, bandingkan luas sebelum/sesudah | Catatan: *10 jebakan geometri* |
| 5 | 1–7 Feb | **CRS mendalam** | PROJ pipeline, DGN95 ↔ SRGI2013, urutan sumbu, `geometry` vs `geography` | Hitung jarak/luas dengan 4 cara (4326, UTM, geography, ellipsoidal), ukur selisihnya | Artikel blog: *"Kenapa luas kebunmu bisa beda 2%"* |
| 6 | 8–14 Feb | **Pemodelan data** | Data temporal (history table, SCD2), declarative partitioning, constraint | Desain skema sensus pokok sawit multi-tahun dengan partisi per tahun/estate | ERD + DDL |
| 7 | 15–21 Feb | **🛠️ Proyek 1a** | `ST_Subdivide`, `CLUSTER`, urutan geohash/Hilbert | Generate 10 juta titik sawit + poligon blok, lalu benchmark GiST vs BRIN, tanpa vs dengan partisi | Script benchmark + grafik |
| 8 | 22–28 Feb | **🛠️ Proyek 1b: vector tiles** | MVT, `ST_AsMVT`, `ST_TileEnvelope` | Sajikan 10 juta titik via **Martin** dan tampilkan di **MapLibre** | ✅ **Milestone 1:** repo + README + blog |

**✅ Uji pemahaman Fase 1** (jawab tanpa AI):
- Kenapa BRIN bisa jauh lebih kecil dari GiST, dan kapan BRIN jadi tidak berguna?
- Apa beda `ST_Intersects` dan `ST_Overlaps` dalam DE-9IM?
- Kenapa `ST_Distance` di SRID 4326 menghasilkan angka yang "aneh"?
- Apa yang terjadi di disk ketika kamu meng-`UPDATE` 1 juta baris di PostgreSQL?

📚 **Sumber:** *PostGIS in Action* (3rd ed.), dokumentasi PostgreSQL bab "Concurrency Control" & "Indexes", blog Crunchy Data (Paul Ramsey), modul *Introduction to PostGIS* (postgis.net/workshops)

---

## ☁️ Fase 2 — Cloud-Native Geospatial & Python (Minggu 9–16 · 1 Mar – 25 Apr)

**Tujuan:** bisa mengolah data spasial tanpa selalu bergantung ke server, dengan format modern yang efisien.

| Mg | Tanggal | Topik | Teori | Praktik Sabtu | Output |
|---|---|---|---|---|---|
| 9 | 1–7 Mar | **GDAL/OGR CLI** | Model data GDAL, driver, VRT | `ogr2ogr` (SHP/GDB → PostGIS → GeoPackage), `gdalwarp`, `gdal_translate` | Cheatsheet GDAL pribadi |
| 10 | 8–14 Mar | **Python vector** *(minggu Lebaran, ringan)* | GeoPandas, Shapely 2 (vectorized), pyproj | Spatial join titik ↔ blok di Python, bandingkan dengan PostGIS | Notebook |
| 11 | 15–21 Mar | **GeoParquet + DuckDB** | Format kolumnar, row group, bbox covering | Export 10 juta titik ke GeoParquet, query dengan **DuckDB Spatial**, bandingkan dengan PostGIS | Benchmark PostGIS vs DuckDB |
| 12 | 22–28 Mar | **Raster & COG** | Tiling, overview, kompresi, HTTP range request | Ubah citra drone 10 cm ke **COG**, baca sebagian via rasterio | Script konversi COG |
| 13 | 29 Mar – 4 Apr | **Data cuaca: xarray + Zarr** | NetCDF, GRIB, Zarr, chunking, dask | Ambil **ECMWF Open Data**, olah dengan xarray, simpan sebagai Zarr | Notebook ECMWF |
| 14 | 5–11 Apr | **STAC** | Katalog, item, asset; STAC API | Query Sentinel-2 via Earth Search (pystac-client) untuk area kebun | Notebook STAC |
| 15 | 12–18 Apr | **🛠️ Proyek 2a** | Zonal statistics (raster × vector) | Pipeline: ECMWF → xarray → curah hujan per blok → GeoParquet | Pipeline script |
| 16 | 19–25 Apr | **🛠️ Proyek 2b** | FastAPI, OGC API Features | Endpoint API untuk forecast per blok, divalidasi dengan data tipping bucket (konsep SBF-mu) | ✅ **Milestone 2:** repo + blog |

**✅ Uji pemahaman Fase 2:**
- Kenapa COG bisa dibaca sebagian dari cloud storage tanpa mengunduh seluruh file?
- Kapan lebih tepat pakai DuckDB + GeoParquet, dan kapan PostGIS?
- Apa dampak ukuran *chunk* Zarr terhadap kecepatan query time-series vs query spasial?

📚 **Sumber:** *Geocomputation with Python* (gratis online), Cloud-Native Geospatial Guide (guide.cloudnativegeo.org), dokumentasi DuckDB Spatial, tutorial xarray, ECMWF Open Data docs

---

## ⚙️ Fase 3 — Data Engineering (Minggu 17–24 · 26 Apr – 20 Jun)

**Tujuan:** naik kelas dari *"bisa bikin script"* menjadi *"bisa bikin pipeline yang andal, teruji, dan otomatis"*.

| Mg | Tanggal | Topik | Teori | Praktik Sabtu | Output |
|---|---|---|---|---|---|
| 17 | 26 Apr – 2 Mei | **Docker & Linux** | Image, layer, volume, network, Compose; dasar bash | Satukan PostGIS + Martin + API dalam satu `docker-compose.yml` | Stack lokal sekali jalan |
| 18 | 3–9 Mei | **Testing & CI** | pytest, fixture database, GitHub Actions | Unit test untuk fungsi spasial (validasi CRS, geometri, bounds Indonesia) | CI hijau ✅ |
| 19 | 10–16 Mei | **Orkestrasi: Airflow** | DAG, task, retry, idempotensi, backfill | Jadikan pipeline ECMWF sebuah DAG harian | DAG berjalan |
| 20 | 17–23 Mei | **dbt + PostGIS** | Model, ref, test, dokumentasi, lineage | Transformasi data mentah → staging → mart (produksi per blok) | dbt docs site |
| 21 | 24–30 Mei | **Data quality** | Data contract, dbt tests, Great Expectations | Aturan kualitas spasial: valid, SRID benar, di dalam batas estate, tanpa duplikat titik | Laporan quality check |
| 22 | 31 Mei – 6 Jun | **CDC & sinkronisasi** | Logical replication, konsep Debezium, pola offline-first mobile | Eksperimen replikasi tabel spasial dan pola sync delta (relevan dengan app survei mobile-mu) | Catatan arsitektur |
| 23 | 7–13 Jun | **🛠️ Proyek 3a** | — | Gabungkan Proyek 2 + Airflow + dbt + test + Docker | Pipeline end-to-end |
| 24 | 14–20 Jun | **🛠️ Proyek 3b** | Observability dasar (log, alert) | Dokumentasi arsitektur (diagram) + alert kalau pipeline gagal | ✅ **Milestone 3** |

**✅ Uji pemahaman Fase 3:**
- Apa arti pipeline *idempoten*, dan kenapa itu penting saat backfill?
- Bagaimana kamu mendeteksi data spasial "rusak" sebelum masuk ke production?
- Apa trade-off sinkronisasi full vs delta untuk aplikasi mobile lapangan?

📚 **Sumber:** DDIA bab 10–11, *Fundamentals of Data Engineering* (Reis & Housley), dokumentasi Airflow & dbt

> [!NOTE]
> Airflow dipilih karena paling banyak muncul di lowongan kerja Indonesia. Dagster atau Prefect bisa dipelajari belakangan, konsepnya mirip.

---

## 🤖 Fase 4 — Skala, Cloud & AI (Minggu 25–32 · 21 Jun – 15 Agu)

**Tujuan:** menguasai pembeda era AI, yaitu data spasial **untuk** AI dan AI **untuk** data spasial.

| Mg | Tanggal | Topik | Teori | Praktik Sabtu | Output |
|---|---|---|---|---|---|
| 25 | 21–27 Jun | **H3 / S2** | Grid global diskrit, resolusi, agregasi | Agregasi 10 juta titik sawit ke H3 (DuckDB/PostGIS `h3` extension) | Peta heatmap H3 |
| 26 | 28 Jun – 4 Jul | **Dasar cloud** | Object storage (S3/GCS), IAM dasar, biaya | Simpan GeoParquet/COG di object storage, query langsung dari DuckDB | Demo query dari cloud |
| 27 | 5–11 Jul | **Data warehouse spasial** | BigQuery GIS (free tier), konsep Sedona | Jalankan query spasial di BigQuery, bandingkan dengan DuckDB | Catatan perbandingan |
| 28 | 12–18 Jul | **Pipeline data GeoAI** | Tiling citra, label, *spatial* train/test split, TorchGeo | Ulang workflow deteksi sawit-mu dengan pipeline data yang rapi dan bisa direproduksi | Pipeline dataset |
| 29 | 19–25 Jul | **Foundation model geo** | SAM (`segment-geospatial`), Prithvi, Clay, embedding | Segmentasi blok/jalan kebun dengan SAM, lalu export hasilnya ke PostGIS | Notebook |
| 30 | 26 Jul – 1 Agu | **pgvector + PostGIS** | Embedding, ANN index (HNSW) | Query hibrid: "blok mirip blok A dalam radius 5 km" | Demo query |
| 31 | 2–8 Agu | **LLM + GIS** | Text-to-SQL, MCP, evaluasi output | Buat 30 pertanyaan spasial, cek hasil SQL dari LLM, catat pola kesalahannya | Artikel: *"Kesalahan umum AI saat menulis SQL spasial"* |
| 32 | 9–15 Agu | **Buffer / catch-up** | — | Selesaikan yang tertinggal dan rapikan semua repo | ✅ **Milestone 4** |

**✅ Uji pemahaman Fase 4:**
- Kenapa *random* train/test split pada data citra bisa membuat akurasi model terlihat palsu bagus?
- Kapan H3 lebih tepat dipakai dibanding spatial index biasa?
- Sebutkan 3 kesalahan yang paling sering dibuat LLM saat menulis query PostGIS.

📚 **Sumber:** dokumentasi H3, TorchGeo tutorials, opengeos/segment-geospatial (Qiusheng Wu), dokumentasi pgvector

---

## 🌴 Fase 5 — Capstone EUDR & Karier (Minggu 33–36 · 16 Agu – 12 Sep)

**Tujuan:** satu proyek yang menggabungkan semua keahlian, dan langsung relevan dengan industri sawit.

| Mg | Tanggal | Topik | Praktik | Output |
|---|---|---|---|---|
| 33 | 16–22 Agu | **Riset EUDR** | Pelajari kebutuhan geolokasi (titik vs poligon), cut-off date 31 Des 2020, dan sumber data (JRC Global Forest Cover 2020, Global Forest Watch) | Dokumen requirement |
| 34 | 23–29 Agu | **Build: engine validasi** | Upload GeoJSON → validasi geometri dan CRS → overlay dengan peta hutan → hitung area berisiko | Engine validasi (PostGIS/DuckDB) |
| 35 | 30 Agu – 5 Sep | **Build: API + UI + deploy** | FastAPI + MapLibre + Docker, laporan PDF/JSON, deploy ke cloud | ✅ **Capstone live** |
| 36 | 6–12 Sep | **Karier** | Update CV (judul: *Spatial Data Engineer*), LinkedIn, README portofolio, latihan interview (system design data spasial) | ✅ **CV v3 + portofolio** |

> [!WARNING]
> Detail implementasi dan tenggat EUDR beberapa kali berubah. Cek regulasi dan panduan resmi Uni Eropa terbaru di Minggu 33 sebelum membangun.

---

## 📊 Tracker Milestone

- [ ] **Fase 0:** environment siap, repo GitHub dibuat
- [ ] **Milestone 1:** Benchmark PostGIS 10 juta titik + vector tiles (28 Feb)
- [ ] **Milestone 2:** Pipeline ECMWF → GeoParquet → API (25 Apr)
- [ ] **Milestone 3:** Pipeline terorkestrasi + dbt + CI (20 Jun)
- [ ] **Milestone 4:** H3, cloud, GeoAI, pgvector, LLM + GIS (15 Agu)
- [ ] **Capstone:** EUDR Compliance Checker live (5 Sep)
- [ ] **CV v3 + portofolio publik** (12 Sep)

---

## 🎯 Hasil Akhir yang Diharapkan

Setelah 36 minggu, kamu punya:
1. **5 repo portofolio** yang saling terhubung dan bisa ditunjukkan ke recruiter
2. **±6 artikel blog** sebagai bukti pemahaman konsep, bukan sekadar bisa pakai tools
3. Profil **hybrid Esri + open-source + cloud-native + AI-aware**, kombinasi yang jarang dimiliki di pasar Indonesia
4. Satu proyek domain (EUDR) yang langsung relevan dengan industri sawit dan komoditas
