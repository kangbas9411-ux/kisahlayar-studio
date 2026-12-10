# KisahLayar Studio

Aplikasi web untuk memotong kolase, menyusun adegan, membuat narasi AI dengan Voice ID yang sama, memasang audio sendiri, menambahkan subtitle, dan mengekspor MP4.

## Menjalankan di komputer

1. Pasang Node.js 18 atau lebih baru.
2. Ekstrak folder proyek.
3. Jalankan `npm install`.
4. Salin `.env.example` menjadi `.env`.
5. Isi `ELEVENLABS_API_KEY` dengan API key milikmu. Jangan pernah membagikan file `.env`.
6. Jalankan `npm start`.
7. Buka `http://localhost:3000` di Chrome atau Edge.

## Cara menggunakan

1. Upload satu kolase, atur baris dan kolom (misalnya 5 × 5), lalu tekan Potong kolase otomatis.
2. Tempel naskah dan pisahkan adegan dengan baris kosong atau baris terpisah.
3. Pilih mode suara AI, muat daftar suara, lalu pilih satu Voice ID. Tombol Buat suara AI pada tiap adegan memakai Voice ID tersebut. Atau pilih mode upload dan unggah file audio.
4. Pastikan semua adegan memiliki audio.
5. Pilih rasio, lalu tekan Buat video MP4.

## Catatan teknis

- Browser merekam komposisi gambar, audio adegan, dan subtitle ke WebM; server mengonversinya menjadi MP4 H.264/AAC menggunakan FFmpeg.
- Suara AI diproses server agar API key tidak ditanam di HTML. Gunakan HTTPS dan autentikasi sebelum aplikasi dipublikasikan ke internet.
- Konsistensi dijaga dengan Voice ID dan model yang dipilih sama; hasil sintesis tetap dapat memiliki variasi prosodi alami. Audio yang sudah dibuat disimpan pada adegan dan tidak otomatis dibuat ulang.
- Untuk produksi publik, tambahkan autentikasi, batas penggunaan, penyimpanan proyek, pembersihan file sementara, dan kebijakan privasi.
- Ekspor MP4 memerlukan browser yang mendukung MediaRecorder WebM serta server yang dapat menjalankan FFmpeg.
