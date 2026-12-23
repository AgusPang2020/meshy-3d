# Meshy 3D — Kit Dokumentasi

Satu tempat untuk semua orang yang terlibat dalam produksi aset 3D dengan [Meshy](https://www.meshy.ai): model dari teks/foto, tekstur ulang, remesh, rigging, animasi, sampai file siap cetak 3D.

Repo ini bukan SDK dan bukan wrapper. Isinya **dokumentasi per peran** plus **skill Hermes** (`skill/`) yang membuat agent bisa langsung menjalankan pekerjaan Meshy lewat CLI, MCP, atau API v2.

## Baca sesuai peran Anda

| Anda | Baca | Isinya |
|---|---|---|
| **User / pemakai** (desainer, marketer, operator) | [`docs/01-untuk-user.md`](docs/01-untuk-user.md) | Apa yang bisa dibuat, cara memesan lewat chat/CLI, kredit, batasan, istilah |
| **Programmer** (integrasi & otomasi) | [`docs/02-untuk-programmer.md`](docs/02-untuk-programmer.md) | Auth, siklus task async, endpoint, contoh kode, penanganan error, rate limit |
| **Owner** (pemilik akun/biaya) | [`docs/03-untuk-owner.md`](docs/03-untuk-owner.md) | Plan, harga kredit per proyek, retensi data, risiko, checklist keputusan |

## Quickstart 60 detik (yang bisa jalan sendiri)

```bash
npm install -g meshy-cli        # butuh Node.js 22 atau 24
meshy auth login                # kode device: buka link, masukkan kode (~10 menit)
meshy balance get               # sisa kredit
meshy make "a low-poly treasure chest" --dry-run   # lihat request + estimasi kredit, tidak mengirim
meshy make "a low-poly treasure chest" -o out/chest/
```

Hasil: `out/chest/model.glb`, `thumbnail.png`, `meta.json`.

## Isi repo

```
README.md                     dokumen ini
docs/01-untuk-user.md         panduan non-teknis
docs/02-untuk-programmer.md   panduan integrasi API/CLI/MCP
docs/03-untuk-owner.md        panduan biaya, kebijakan, risiko
skill/SKILL.md                skill Hermes: mental model + indeks referensi
skill/references/*.md         8 file rujukan mendalam (model, kredit, printing, rigging, …)
```

## Pasang skill Hermes

```bash
cp -r skill ~/.hermes/skills/creative/meshy-3d
```

Setelah itu agent memuatnya otomatis saat tugas menyentuh 3D, dan bisa membuka referensi rinci sesuai kebutuhan (`references/models-and-credits.md`, `references/printing.md`, dst.).

## Status dokumentasi

- Disusun Desember 2026 dari dokumentasi resmi Meshy (API v2) dan diverifikasi terhadap `meshy-cli` 1.2.0 di Linux.
- API **v1** sudah usang: tidak ada fitur baru setelah 15 Jan 2027, dan endpoint v1 yang punya padanan v2 berhenti 15 Mar 2027. Semua contoh di sini memakai **v2**.
- Harga kredit dan daftar model bisa berubah; angka di sini adalah harga saat dokumen ditulis. Sumber otoritatif tetap `https://docs.meshy.ai/api/pricing` dan `meshy schema <command>`.

## Lisensi

MIT — lihat [LICENSE](LICENSE). Meshy adalah layanan pihak ketiga dengan syarat penggunaan sendiri.
