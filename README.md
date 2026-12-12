# Pilar ERP · Installer

Aplikasi kasir, stok, dan pembukuan untuk toko, resto, dan UMKM dari **PT Pilar Sukses Sinergi**.
Repo ini hanya berisi **installer** dan **riwayat perubahan**. Kode sumber tidak dipublikasikan.

## Unduh

**Versi terbaru: 1.0.127** (12 Desember 2026)

- **[PilarErp-Setup.exe](https://github.com/NaviaAng/pilar-erp-installer/releases/latest/download/PilarErp-Setup.exe)** (2,2 MB)
- Semua versi: [Releases](https://github.com/NaviaAng/pilar-erp-installer/releases)
- Juga tersedia di https://app.pilarsukses.com/unduh/

SHA-256 installer 1.0.127: `a96f78efa04be9a274bfb76b7dd67f9e67cc5e5413ec193f6a12de5b911e1062`

## Pasang

1. Jalankan `PilarErp-Setup.exe`. Tidak perlu hak administrator.
2. Installer memilih versi aplikasi sendiri: Windows 10/11 64-bit memakai versi utama; Windows 7 SP1, 8.1, atau Windows 32-bit memakai versi kompatibel
   yang butuh .NET Framework 4.8 (bila belum ada, installer menunjukkan tautan unduhnya).
3. Aplikasi diunduh dari server Pilar ERP (±90 MB, atau ±40 MB untuk Windows 7), lalu pintasan dibuat di Start Menu dan Desktop.
4. Windows bisa menampilkan peringatan SmartScreen karena installer belum ditandatangani: pilih **More info** › **Run anyway**.
5. Windows 7 yang jarang diperbarui bisa gagal dengan pesan *Server Certificate Invalid or not present*. Jawab **Yes** pada **Perbaiki sekarang?**:
   installer memasang sertifikat root ISRG Root X1 dan mengaktifkan TLS 1.2. Bila diminta, pasang juga update Windows **KB3140245** dari Microsoft Update
   Catalog, restart, lalu jalankan installer lagi.

Installer hanya dibutuhkan untuk PC baru. PC yang sudah terpasang memperbarui diri sendiri saat Anda menekan **Masuk**.

## Riwayat perubahan

Lihat [CHANGELOG.md](CHANGELOG.md), atau catatan di tiap [Release](https://github.com/NaviaAng/pilar-erp-installer/releases).

## Kontak

WhatsApp [+62 821-2329-0005](https://wa.me/6282123290005) · [pilarsuksessinergi@gmail.com](mailto:pilarsuksessinergi@gmail.com) · [erp.pilarsukses.com](https://erp.pilarsukses.com)
