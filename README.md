# 404 FRIENDS — Circle Hub

Website statis untuk circle, siap deploy ke GitHub Pages atau Netlify.

## Cara menjalankan
- Buka `index.html` di browser, atau upload seluruh isi folder ke GitHub Pages / Netlify.
- Klik **ENTER THE CIRCLE** untuk masuk.
- Edit profil anggota lewat tombol **Edit profile**. Foto profil dipilih dari perangkat.
- Upload kenangan di menu Memories.
- Chat, polling, profil, dan galeri disimpan di `localStorage` browser.

## Catatan penting
Versi ini adalah prototype front-end dengan penyimpanan lokal. Data tidak otomatis tersinkron ke perangkat anggota lain. Chat juga belum real-time lintas perangkat. Untuk circle privat multi-user, perlu backend seperti Firebase atau Supabase, autentikasi, database, dan aturan keamanan.

Foto disimpan sebagai data lokal di browser; gunakan foto berukuran kecil agar tidak memenuhi kuota penyimpanan.

## Beach memories
Tiga foto pantai yang disediakan sudah disertakan di `assets/` dan dipasang sebagai pinned memory berjudul **A Day by the Sea — Our Little Escape**. Tombol Google Drive membuka folder:
https://drive.google.com/drive/folders/1DvbZ68IDxEROVSktf-9IBrR3UpEIouhW

Catatan: isi folder Google Drive tidak dapat disalin otomatis dari tautan folder di versi ini. Tombolnya memberi akses langsung ke folder; untuk menampilkan foto-foto lain langsung di galeri website, unduh foto dari Drive lalu unggah melalui fitur galeri atau kirimkan fotonya di chat.
