# Programming Learning Labs

Koleksi project kecil C++ dan Pascal yang dibuat untuk melatih algoritma, input/output, rekursi, pemrosesan data, serta aplikasi console dan GUI sederhana. Repository ini adalah learning lab; tiap folder berdiri sendiri dan tidak diklaim sebagai software production.

## C++

- `cpp/tower-of-hanoi/` — simulasi rekursif Tower of Hanoi.
- `cpp/lottery-game/` — permainan angka acak berbasis CLI.
- `cpp/graduation-results/` — file I/O, sorting, dan searching.
- `cpp/cashier-system/` — alur transaksi kasir sederhana.

Tiga project pertama memakai elemen console Windows. `cashier-system` dapat dikompilasi dengan compiler C++17 pada Linux.

## Pascal

- `pascal/chess-gui/` — latihan GUI dan event handling dengan Lazarus.
- `pascal/ascii-maze/` — navigasi labirin dalam terminal.
- `pascal/geometry-calculator/` — perhitungan bangun datar dan bangun ruang.

Source Lazarus/Pascal dipertahankan, sedangkan executable, object file, cache compiler, backup IDE, dan archive generated tidak disalin.

## Menjalankan Contoh

```bash
g++ -std=c++17 -Wall -Wextra cpp/cashier-system/main.cpp -o /tmp/cashier
```

Untuk project Pascal gunakan Free Pascal/Lazarus yang sesuai. Sebagian project console memakai API terminal yang lebih mudah dijalankan pada Windows.

## Status Project

Koleksi selesai sebagai learning archive. Asal snapshot tersedia di [MIGRATION.md](MIGRATION.md).
