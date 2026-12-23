# Prototipe Online Condition Monitoring Motor Listrik 3 Fase

Dasbor web sederhana untuk memantau kondisi motor listrik 3 fase secara online, dengan diagnosis otomatis dan notifikasi peringatan. Dibuat sebagai prototipe untuk pengembangan produk.

> **Catatan:** seluruh data pada prototipe ini adalah **data simulasi**, bukan pengukuran nyata. Notifikasi WhatsApp juga masih **simulasi** dan belum mengirim pesan sungguhan.

## Fitur

- Skor kesehatan motor (0–100) dengan status Normal, Waspada, atau Alarm.
- Enam parameter utama dengan ambang peringatan dan alarm:
  - Getaran RMS bearing (mm/s)
  - Suhu bearing (°C)
  - Suhu belitan stator (°C)
  - Resistansi isolasi (MΩ)
  - Unbalance arus (%)
  - Indeks sideband MCSA (dB)
  - Arus rata-rata (A)
- Grafik tren tiga menit terakhir untuk setiap parameter.
- Spektrum getaran sederhana (1x, 2x, BPFO, BPFI).
- Diagnosis otomatis berbasis aturan.
- Log alarm dengan debounce tiga sampel untuk mengurangi alarm palsu.
- Tujuh skenario simulasi: kondisi normal, arus tidak seimbang, batang rotor retak, kerusakan bearing, unbalance mekanik, degradasi isolasi, dan beban lebih.
- Panel notifikasi WhatsApp simulasi (pilihan nomor, level pemicu, dan riwayat pesan).

## Cara menjalankan

Tidak perlu instalasi atau server. Cukup buka file `index.html` di browser modern (Chrome, Edge, Firefox, Safari).

```bash
git clone https://github.com/<username>/dashboard-motor-3fase.git
cd dashboard-motor-3fase
# buka index.html di browser
```

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub, misalnya `dashboard-motor-3fase`.
2. Pastikan file `index.html` dan `README.md` ada di root branch `main`.
3. Buka **Settings → Pages**.
4. Pada bagian **Build and deployment**, pilih:
   - **Source:** Deploy from a branch
   - **Branch:** `main`, folder `/ (root)`
5. Klik **Save**. Setelah beberapa menit, situs tersedia di:

   `https://<username>.github.io/dashboard-motor-3fase/`

GitHub Pages untuk repository privat memerlukan paket berbayar. Untuk repository gratis, halaman akan terbuka untuk publik.

## Struktur file

```
dashboard-motor-3fase/
├── index.html   # seluruh dasbor (HTML, CSS, dan JavaScript dalam satu file)
└── README.md    # dokumentasi ini
```

Tidak ada dependensi eksternal, dan tidak ada data yang dikirim ke server mana pun. Seluruh logika berjalan di browser.

## Batasan prototipe

- Data sensor masih dibangkitkan secara acak dan terkendali oleh skenario simulasi.
- Ambang batas (warn dan alarm) adalah nilai awal. Perlu dikalibrasi dengan baseline motor sehat dan motor rusak sebelum dipakai di lapangan.
- Notifikasi WhatsApp belum terhubung ke layanan apa pun. Di lapangan, pengiriman harus dilakukan oleh server atau edge device yang memanggil WhatsApp Business API atau gateway WA, dengan penerima yang sudah menyetujui menerima pesan.
- Nomor HP yang dimasukkan hanya ada di halaman selama dibuka. Tidak disimpan dan tidak dikirim ke mana pun.
- Diagnosis otomatis adalah panduan awal, bukan pengganti penilaian teknisi yang berkompeten.

## Rencana pengembangan

1. Kalibrasi ambang batas dengan motor uji di bench.
2. Ganti data simulasi dengan pembacaan sensor nyata (CT split-core, akselerometer, PT100).
3. Hubungkan ke edge device (ESP32 atau Raspberry Pi) melalui MQTT atau Modbus TCP.
4. Simpan riwayat di TimescaleDB atau InfluxDB dan tampilkan di Grafana.
5. Integrasikan notifikasi WhatsApp melalui server dengan cooldown per parameter.

## Lisensi

Belum ditentukan. Tambahkan file `LICENSE` sebelum repository dibagikan secara publik.
