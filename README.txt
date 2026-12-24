GitHub Pages: upload semua file. Pertahankan config.js lama jika sudah diisi. Token publik: gunakan bot sementara; jangan kirim data sensitif. Tambahkan music.mp3 dan video.mp4 di root. Tambahkan assets/jumpscare.png, jumpscare.mp3, gift-open.mp3, kiss.mp3, hug.mp3. Kamera hanya merekam jika checkbox persetujuan aktif. Rekaman dikirim sebagai dokumen Telegram agar WebM/MP4 kompatibel. Matikan kamera untuk membatalkan. Belum diuji dengan bot asli.

V5: status diagnostik Telegram; MP4 via sendVideo, WebM via sendDocument. Kamera dan checkbox persetujuan wajib. Tidak ada audio mikrofon.

V6: floating camera; explicit consent on camera button; MP4 preferred, WebM fallback. Camera and Telegram require live testing.

V7: recording continues for 5 seconds after jumpscare closes, with visible REC status. Camera off cancels recording.

V8: Kamera dan mikrofon diaktifkan bersamaan dengan persetujuan rekaman video dan suara. MP4/AAC jika didukung, WebM/Opus sebagai cadangan.

V9: Notifikasi kunjungan sekali per sesi tab, dengan pemberitahuan di intro. /gift dihapus dari remote commands (kado cerita tetap ada). /cium dan /kiss memakai assets/kiss.mp3; /ring memakai assets/ring.mp3 sampai panggilan ditutup. Autoplay bergantung pada izin browser.
