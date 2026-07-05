# Gemini Workspace & Operational Device Tracker

A professional, stealthy device monitoring solution hidden behind an elegant Gemini AI Workspace interface. This project allows operational teams to track multiple devices seamlessly through web browsers, tracking IP shifts, geographic locations, and unique hardware states in real-time.

## Key Features

* **Stealth Tracking Engine:** Runs silently in the background using asynchronous telemetry polling.
* **Persistent Fingerprinting:** Generates and stores a unique UUID (`localStorage`) to continuously track the same device even if the IP or network location changes.
* **Gemini AI Professional UI:** A clean, modern dark-themed terminal styled with Tailwind CSS to blend operational metrics into a daily workflow interface.
* **Real-time Synchronization Status:** Includes an operational console badge showing the active heartbeat and sync state of the device.
* **Supabase Cloud Integration:** Directly streams device telemetry into a PostgreSQL cloud database without requiring an intermediate backend server.
* **Advanced Hardware & Network Parsing:** Extracts device model/brand names (e.g., specific Android models, iPhone hardware types), platform OS architectures, and dedicated network providers (ISP).
* **Precise Geolocation Log:** Separates city, region, and country parameters alongside raw numeric coordinates (`latitude` & `longitude`) for map plotting.

## Core Architecture & Workflow

1.  **Initialization:** The webpage sets a persistent `OPERATIONAL_DEVICE_ID` in the browser cache.
2.  **Telemetry Gathering:** Requests raw geographic coordinates, regional strings, public IP addresses, and ISP names via secure background APIs.
3.  **Metadata Parsing:** Analyzes the browser's User-Agent to extract specific hardware brands and operating systems.
4.  **Database Streaming:** Packages the aggregated payload and uses the Supabase Client SDK to directly insert data rows in real-time.
5.  **Heartbeat Cycle:** Executes instantly on page load and schedules automated recursive checks every 5 minutes.

## Technical Implementation

* **Frontend:** HTML5, Tailwind CSS (via CDN), Vanilla JavaScript (ES6+)
* **Database & API:** Supabase (PostgreSQL)
* **Icons:** FontAwesome v6
* **Data Feeds:** External IP and geolocation tracking APIs

## Deployment

Deploy directly onto **GitHub Pages** to avoid CORS policy blockages over local file systems (`file://`). Simply enable GitHub Pages in your repository settings pointing to the `main` branch.

---

# Gemini Workspace & Pelacak Perangkat Operasional (Versi Indonesia)

Solusi pemantauan perangkat tersembunyi (*stealth*) profesional yang dikemas di balik antarmuka Gemini AI Workspace yang elegan. Proyek ini mendeteksi banyak perangkat operasional secara mulus melalui browser web, melacak perubahan IP, lokasi geografis, dan status *hardware* secara *real-time*.

## Fitur Utama

* **Mesin Pelacak Stealth:** Berjalan senyap di latar belakang menggunakan pengambilan data telemetri asynchronous.
* **Sidik Jari Perangkat Persisten (Fingerprinting):** Membuat dan menyimpan UUID unik (`localStorage`) untuk terus melacak perangkat yang sama meskipun IP atau jaringan lokasi berubah.
* **Antarmuka Profesional Gemini AI:** Tampilan terminal *dark-theme* yang bersih dan modern menggunakan Tailwind CSS untuk menyamarkan metrik operasional ke dalam antarmuka kerja harian.
* **Status Sinkronisasi Real-time:** Dilengkapi dengan *badge* konsol operasional yang menunjukkan detak jantung (*heartbeat*) sistem dan status sinkronisasi aktif dari perangkat.
* **Integrasi Cloud Supabase:** Mengirim data telemetri secara langsung ke database cloud PostgreSQL tanpa membutuhkan server backend tambahan.
* **Analisis Perangkat & Jaringan Tingkat Lanjut:** Mendeteksi tipe merk/model perangkat secara spesifik (seperti tipe HP Android atau iPhone), arsitektur OS, serta nama penyedia jaringan internet (ISP).
* **Log Geolokasi Presisi:** Memisahkan parameter kota, wilayah/provinsi, negara, serta koordinat angka murni (`latitude` & `longitude`) untuk kebutuhan pemetaan.

## Arsitektur Inti & Alur Kerja

1.  **Inisialisasi:** Halaman web menanamkan `OPERATIONAL_DEVICE_ID` persisten di dalam cache browser.
2.  **Pengumpulan Telemetri:** Meminta koordinat geografis murni, string wilayah, IP publik, dan nama provider (ISP) melalui latar belakang menggunakan API yang aman.
3.  **Analisis Metadata:** Membedah string User-Agent dari browser untuk mengekstrak merk perangkat fisik dan jenis sistem operasi.
4.  **Aliran Data Database:** Mengemas seluruh payload dan menggunakan Client SDK Supabase untuk langsung memasukkan baris data ke tabel secara real-time.
5.  **Siklus Detak Jantung (Heartbeat):** Dieksekusi instan saat halaman dimuat dan dijadwalkan ulang secara otomatis setiap 5 menit.

## Implementasi Teknis

* **Frontend:** HTML5, Tailwind CSS (via CDN), Vanilla JavaScript (ES6+)
* **Database & API:** Supabase (PostgreSQL)
* **Ikon:** FontAwesome v6
* **Sumber Data:** API pelacakan IP dan geolokasi eksternal

## Penerapan (Deployment)

Terapkan langsung di **GitHub Pages** untuk menghindari pemblokiran kebijakan CORS jika dijalankan di sistem file lokal (`file://`). Cukup aktifkan fitur GitHub Pages di pengaturan repositori lu dan arahkan ke branch `main`.