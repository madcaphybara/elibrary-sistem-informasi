# TAU e-Library — Arsip 3D Buku Sistem Informasi

**Live Demo:** https://madcaphybara.github.io/elibrary-sistem-informasi/

Halaman arsip katalog buku 3D interaktif (*Curved 3D Book Archive*) berisi kurasi **20 buku cetak bidang Sistem Informasi** (tahun terbit **2009–2022**) yang dihimpun langsung dari katalog OPAC SLiMS **TAU e-Library** (Tanri Abeng University — `https://library.tau.ac.id/index.php`).

Dibangun dalam satu berkas mandiri (`index.html`) menggunakan **plain HTML, CSS, dan vanilla JavaScript** tanpa framework maupun library eksternal.

## Fitur Utama

- **Rak Buku 3D Melengkung (`requestAnimationFrame`):** 20 buku disusun secara kronologis dalam 3 loop virtual dengan geometri busur invers-perspektif, *hover lift*, *3D cover tilt*, serta 20 ilustrasi sampul *duotone screen-print* SVG vektor.
- **Animasi Tanpa Opacity Fade:** Pergantian caption menggunakan *mask slide* (Web Animations API), sedangkan lembar detail mekar langsung dari posisi sampul melalui `clip-path: inset(...)` disertai efek *ink-bleed* SVG (`feTurbulence` + `feDisplacementMap`).
- **Lini Masa 2008–2024 & Indeks Koleksi:** Navigasi melalui drag rak, scroll wheel, klik punggung buku/sampul, tombol panah/keyboard (`←`, `→`, `Enter`, `Esc`), garis lini masa interaktif, dan panel **KOLEKSI** dengan filter 4 rumpun topik Sistem Informasi.
- **Tautan Langsung ke OPAC Resmi:** Setiap buku memiliki nomor panggil, ISBN, penerbit, status ketersediaan rak, dan tombol langsung menuju rekaman bibliografi resmi di `library.tau.ac.id`.

## Menjalankan Secara Lokal

Cukup buka berkas `index.html` langsung di browser, atau jalankan server statis lokal:

```bash
python -m http.server 8765
```

Lalu buka `http://127.0.0.1:8765/index.html`.
