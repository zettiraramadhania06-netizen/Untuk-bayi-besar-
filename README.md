# Untuk Bayi Besar (Website Mini)

Ini adalah versi siap-deploy dari website mini "Dari Bayi Pendek untuk Kamu".
Layout menggunakan React (via CDN) dan file ini bisa langsung di-deploy sebagai **static site** (mis. ke Vercel, Netlify, GitHub Pages).

## Cara pakai (langkah singkat)

1. **Download instrumental piano bebas lisensi**  
   - Rekomendasi sumber: Mixkit (https://mixkit.co), Pixabay (https://pixabay.com/music/), FreePD (https://freepd.com), atau Mixkit Piano collection.
   - Pilih instrumental piano lembut yang kamu suka dan **download file MP3**.

2. **Masukkan file musik**  
   - Buat folder `assets` di dalam folder proyek.  
   - Ganti nama file MP3 yang kamu download menjadi `music.mp3` dan letakkan di `assets/music.mp3`.
   - (Alternatif) Jika kamu ingin menggunakan link langsung (hosted URL), edit `index.html` dan ganti `src="assets/music.mp3"` pada tag &lt;source&gt; dengan URL file MP3 tersebut.

3. **Coba buka lokal (opsional)**  
   - Buka `index.html` di browser (double-click).  
   - Perhatikan: beberapa browser membatasi autoplay audio — klik sekali pada halaman untuk mengaktifkan musik.

4. **Deploy ke Vercel (gratis)**  
   - Buat akun di https://vercel.com (gratis).  
   - Klik "Add New" → "Import" → pilih "Upload" atau hubungkan repository GitHub yang berisi file ini.  
   - Pilih framework **"Other"** atau "Static Site" jika diminta.  
   - Deploy, dan dalam beberapa detik kamu akan mendapatkan URL seperti `https://untuk-bayi-besar.vercel.app`.

## Kustomisasi cepat
- Ubah teks pesan di `index.html` (bagian JSX) jika ingin menambahkan lebih banyak kutipan.
- Ubah judul halaman pada &lt;title&gt; di `index.html`.
- Jika ingin versi React penuh (create-react-app / Next.js), beri tahu aku dan aku bantu siapkan repo lengkap.

## Catatan hak cipta
- Lagu asli (versi berbayar / berhak cipta) **tidak disertakan**. Gunakan hanya instrumental yang **bebas lisensi** atau milikmu sendiri.

Semoga pacarmu suka — kalau mau, aku bisa bantu upload ke Vercel dan atur langkah-langkahnya juga. 💌
