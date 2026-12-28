# NDUT GAME STORE

Marketplace akun game responsive berbasis React + Vite. Sudah berisi katalog, pencarian, filter kategori, urutan harga, detail produk, order WhatsApp, dan dashboard admin.

## Jalankan secara lokal
1. Install Node.js 18 atau lebih baru.
2. Ekstrak folder project.
3. Jalankan `npm install`.
4. Salin `.env.example` menjadi `.env`.
5. Isi `VITE_WHATSAPP_NUMBER` dengan nomor WhatsApp admin format internasional tanpa `+`.
6. Jalankan `npm run dev`.

Tanpa konfigurasi Supabase, website berjalan dalam **mode preview**: produk demo dan perubahan admin tersimpan di browser yang sama (localStorage). Login admin dan sinkronisasi lintas perangkat belum aktif.

## Aktifkan database dan admin online
1. Buat project di Supabase.
2. Buka SQL Editor dan jalankan seluruh isi `supabase.sql`.
3. Dari Authentication > Users, buat akun admin dengan email/password.
4. Salin UUID user tersebut, lalu jalankan perintah INSERT admin di bagian akhir `supabase.sql` dengan UUID sebenarnya.
5. Buat file `.env` berdasarkan `.env.example`, isi `VITE_SUPABASE_URL` dan `VITE_SUPABASE_ANON_KEY` dari Project Settings > API.
6. Jalankan `npm install` lalu `npm run build` untuk memastikan build berhasil.

Catatan: dashboard produk saat ini menerima URL gambar. Upload file gambar langsung ke Supabase Storage dapat ditambahkan berikutnya; bucket dan kebijakan Storage sudah disiapkan di SQL.

## Publikasikan ke internet dengan Vercel
1. Upload folder project ini ke repository GitHub.
2. Import repository di Vercel.
3. Tambahkan environment variables `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, dan `VITE_WHATSAPP_NUMBER` pada Vercel Project Settings.
4. Deploy. Vercel akan menjalankan `npm run build` dan menerbitkan URL publik.

## Penting
- Jangan pernah menaruh Supabase `service_role` key di frontend. Gunakan anon key saja dan pertahankan RLS.
- Ganti data contoh, gambar, testimoni, dan nomor WhatsApp dengan data milik toko yang benar.
- Gunakan hanya akun yang memang boleh dialihkan sesuai aturan game/platform. Jelaskan risiko, bukti kepemilikan, kebijakan refund, dan ketentuan transaksi sebelum pembayaran.
- Order WhatsApp pada versi ini membuat pesan konfirmasi; pembayaran dan escrow tidak diproses otomatis.
