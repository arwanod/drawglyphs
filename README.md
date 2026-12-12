# Tulis Huruf (drawglyphs)

Web app sederhana untuk latihan menulis huruf. Cukup satu file HTML, tanpa build.

- Halaman depan: grid 94 karakter Basic Latin (huruf besar, huruf kecil, angka, tanda baca) beserta progres dan tombol **Hapus semua**.
- Lembar tulis: garis bantu, bayangan huruf tipis (font Andika), kuas monoline, Undo/Redo, tebal kuas, dan tombol hapus per huruf.
- Tulisan tersimpan otomatis di `localStorage` browser.
- Dioptimalkan untuk iPad/tablet: tata letak tegak & mendatar, Apple Pencil dengan penolakan telapak tangan ("Pencil saja"), ketuk dua jari untuk undo, tanpa zoom/scroll tak sengaja saat menulis. Bisa ditulis dengan jari; saat mode "Pencil saja" aktif, muncul pesan dengan tombol "Pakai jari".
- Tampilan selalu terang seperti kertas, juga saat perangkat memakai Dark Mode, dan didukung Safari versi lama.
- Keyboard: `Ctrl+Z` undo, `Ctrl+Shift+Z` / `Ctrl+Y` redo, `←` `→` pindah huruf, `Esc` kembali.

## Menjalankan

Buka `index.html` di browser, atau aktifkan GitHub Pages untuk repo ini.
