## 1. Kendala Teknis Perangkat (Hardware & Sistem File)
Meskipun kode sudah diperbaiki, aplikasi tidak dapat di-*build* atau dijalankan secara lokal karena limitasi spesifikasi perangkat yang memicu gagalnya sistem WSL2:
-SIGBUS (Bus Error) & Segmentation Faul terjadi saat menjalankan `docker compose build` dan proses mengekstrak dependensi. RAM/Memori yang dialokasikan untuk WSL2 tidak mencukupi untuk melakukan *build* monorepo yang berat.
-Input/Output Error & ENOENT terjadi saat mencoba instalasi lokal (`bun install`). Sistem file pada WSL2 (setelah dipindah ke Drive D untuk menghemat *storage*) menolak pembuatan *symbolic link* (`failed to link package`), menyebabkan instalasi dependensi selalu gagal secara fisik.

## 2. Langkah Troubleshooting yang Telah Dilakukan
Saya telah mengikuti seluruh pedoman instruksi CLI dari asisten praktikum, termasuk:
1. Membersihkan *cache* secara total (`docker builder prune -a -f` dan `bun pm cache rm`).
2. Menghapus folder `node_modules` lama yang *corrupt*.
3. Memaksa Docker build menggunakan *Network Host* (`--build-arg BUILDKIT_INLINE_CACHE=1`).
4. Melakukan *Hard Reset* pada WSL2 (`wsl --shutdown`) dan Docker Desktop.
5. Mencoba instalasi tanpa *symlink* (`bun install --backend=copy`).

