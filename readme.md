📌 Deskripsi
Service frontend untuk menampilkan notifikasi terkait transaksi dan laporan.

⚙️ Tech Stack
- React.js
- Webpack 5

🔗 Integrasi
Diekspos ke fe-host-mm melalui remote entry Webpack.

📝 Catatan
- Gunakan state management sederhana (Context/Redux) jika notif butuh real-time.
- Pastikan komunikasi dengan backend via WebSocket / SSE jika ada push notif.

🏗 Arsitektur
- Microfrontend: independen, di-load via host.
- Microservices: konsumsi data dari service notifikasi backend.