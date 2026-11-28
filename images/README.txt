Folder ini berisi foto dan thumbnail galeri kelas 7K.

- Foto potret olahraga: potoklas.jpeg, potoklas2.jpeg, dan seterusnya.
- Foto Hari Batik (landscape 16:9): haribatik1.jpeg, dan seterusnya.
- Foto guru: guru1.jpeg sampai guru8.jpeg.
- Foto Sumpah Pemuda: sumpah pemuda*.jpeg.
- Thumbnail: thumbs/nama-file.jpg.
- Ukuran thumbnail foto potret: 225 × 400 piksel.
- Ukuran thumbnail foto landscape: 450 × 253 piksel.
- Ukuran foto utama: 720 × 1280 (potret) dan 1280 × 720 (landscape).
- Hero beranda memakai potoklas-320.jpg dan potoklas-480.jpg agar sesuai
  dengan ukuran tampilannya.

Untuk memperbarui galeri, jalankan:
    python scripts/generate_gallery.py

Generator mengelompokkan foto berdasarkan nama, memakai thumbnail jika
tersedia, lalu menandai foto landscape dengan "wide": true supaya grid tidak
memotongnya.

