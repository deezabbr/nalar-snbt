# Nalar — PWA Android

Paket ini mengubah file Nalar HTML menjadi Progressive Web App (PWA) yang dapat dipasang dari Chrome Android. Pada perangkat/browser yang mendukungnya, Chrome akan menangani pembuatan WebAPK saat pengguna memasang aplikasi.

## Isi paket
- `index.html` — aplikasi Nalar asli, dengan bank soal tertanam.
- `manifest.webmanifest` — identitas dan konfigurasi instalasi PWA.
- `sw.js` — service worker untuk cache aplikasi dan penggunaan offline.
- `icons/` — ikon aplikasi 192 px dan 512 px.

## Cara menjalankan dan memasang di Android
1. Unggah seluruh isi folder ini ke hosting statis yang mendukung HTTPS (misalnya GitHub Pages, Netlify, atau hosting sendiri).
2. Pastikan `index.html`, `manifest.webmanifest`, `sw.js`, dan folder `icons/` berada pada direktori yang sama.
3. Buka URL situs tersebut melalui Chrome di Android.
4. Tunggu sampai halaman termuat, lalu buka menu Chrome (⋮) dan pilih **Install app / Pasang aplikasi** atau **Add to Home screen / Tambahkan ke layar utama**.
5. Jalankan Nalar dari ikon di layar utama. Setelah kunjungan pertama dan cache selesai, aplikasi dapat dibuka tanpa koneksi internet.

## Catatan penting
- PWA/WebAPK memerlukan HTTPS (localhost hanya untuk pengembangan).
- WebAPK dibuat oleh Chrome/Android ketika fitur instalasi tersedia; paket ini bukan file APK mandiri.
- Progres belajar tetap menggunakan IndexedDB pada penyimpanan browser/aplikasi. Gunakan fitur Ekspor di Nalar secara berkala sebagai cadangan.
- Jika memperbarui file aplikasi, naikkan versi `CACHE_NAME` di `sw.js` (contoh `nalar-pwa-v2`) agar cache lama dibersihkan.
- Font Google dapat memerlukan internet pada pemuatan pertama; aplikasi memiliki font fallback.
- Pastikan URL hosting tidak berubah setelah instalasi karena data dan service worker terkait dengan origin situs.

## Perubahan teknis yang diterapkan
- Menambahkan Web App Manifest, metadata Android/iOS, ikon aplikasi, dan registrasi service worker.
- Menambahkan cache app-shell agar aplikasi dapat dibuka kembali secara offline.
- Memperbaiki pembentukan tanggal harian agar memakai tanggal lokal perangkat, bukan tanggal UTC.
- Mempertahankan struktur dan data bank soal asli.
