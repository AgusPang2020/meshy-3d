# Untuk User — membuat aset 3D tanpa ngoding

Panduan ini untuk Anda yang **memakai** layanan, bukan yang membangun integrasinya. Tidak perlu paham API. Kalau Anda memakai bot Hermes di Telegram, cukup minta dalam bahasa biasa: *"buatkan model 3D low-poly dari foto ini"*.

---

## 1. Apa yang bisa dibuat

| Permintaan Anda | Hasil | Kredit |
|---|---|---|
| "Buat model dari deskripsi" | Model 3D bertekstur (GLB) | 20–35 |
| "Ubah foto ini jadi model 3D" | Model 3D bertekstur dari 1 foto | 20–35 |
| "Buat dari 3–4 foto (depan, samping, belakang)" | Model yang sisi belakangnya tidak menebak | 20–35 |
| "Ganti teksturnya" / "buat versi kayu tua" | Model sama, tekstur baru | 10 (15 untuk 8K) |
| "Buat versi low-poly" | Versi ringan dengan detail permukaan tetap terjaga | 20 (40 dengan versi detailnya) |
| "Rig karakter ini" + "animasi melambai" | Karakter bertulang + file animasi | 5 + 3 per animasi |
| "Buat model siap cetak" | Model tanpa tekstur + hasil cek cetak | 20 (31 kalau perlu perbaikan) |
| "Cetak berwarna" | File 3MF multi-warna untuk slicer | 40–50 |
| "Buat relief dari foto untuk laser/CNC" | Relief + depth map | 20 |
| "Bikin gambar referensi dulu" | Gambar (PNG), bukan model | 3–12 |

Yang **tidak** bisa: model dari foto benda fisik untuk gantungan kunci/figur kemasan khusus (Creative Lab, jalur terpisah), dan model yang meniru karakter/IP berhak cipta — input seperti itu diblokir moderasi.

---

## 2. Cara memakainya

### Lewat bot Hermes (paling mudah)

Cukup jelaskan hasil akhirnya, bukan teknisnya:

> "Buatkan model 3D low-poly untuk game: peti kayu dengan pita besi, sekitar 5.000 segitiga, tekstur bersih. Kirim file GLB-nya."

Agent akan memilih model dan pengaturan yang sesuai, menampilkan estimasi kredit, lalu mengirim filenya. Kalau Anda tidak yakin harus bilang apa, sebutkan **untuk apa** aset itu dipakai (game, render produk, atau cetak 3D) — itu yang menentukan pilihan mesin.

### Lewat terminal (kalau Anda mau lihat sendiri)

```bash
meshy balance get                                  # sisa kredit
meshy make "a wooden treasure chest" --dry-run     # lihat estimasi, tidak memotong kredit
meshy make "a wooden treasure chest" -o out/peti/  # jalankan
```

Batas aman: tambahkan `--max-credits 30` supaya perintah menolak berjalan kalau estimasinya lebih mahal dari itu.

---

## 3. Yang perlu Anda tahu soal kredit

- Kredit dipotong **per task**, bukan per menit. Task yang gagal otomatis dikembalikan.
- Menekan tombol "coba lagi" setelah timeout bisa membuat **task kedua** dan memotong kredit dua kali. Kalau ragu, minta agent mengecek daftar task dulu, jangan membuat ulang.
- Patokan kasar: satu aset game siap pakai (model + rig + 3 animasi) ≈ **29 kredit**; satu aset low-poly ≈ **20 kredit**; draf cepat ≈ **15 kredit**.
- Model yang dibuat lewat CLI/API **tidak muncul di web app Meshy** dan file-nya hanya disimpan **3 hari** (14 hari untuk tim Studio). Selalu minta file disimpan ke folder lokal.

---

## 4. Istilah yang sering muncul

| Istilah | Artinya |
|---|---|
| **GLB** | Format model 3D paling umum; sudah berisi mesh + tekstur dalam satu file |
| **FBX / OBJ** | Format untuk masuk ke Blender, Unity, Unreal, 3ds Max |
| **STL / 3MF** | Format untuk slicer dan printer 3D (3MF bisa menyimpan warna) |
| **Polycount / face count** | Jumlah segitiga; makin kecil makin ringan, cocok untuk game/mobile |
| **Low-poly** | Model ringan bergaya sederhana |
| **Quad vs triangle** | Segi empat lebih mudah diedit/di-rig di Blender; segitiga lebih universal |
| **Rigging** | Memberi tulang pada karakter supaya bisa dianimasikan |
| **Retexture** | Mengganti/mengecat ulang tekstur tanpa mengubah bentuk |
| **Remesh** | Mengubah jumlah dan jenis segitiga |
| **T-pose / A-pose** | Posisi standar karakter supaya rig-nya benar |
| **Watertight** | Model tertutup rapat tanpa lubang — syarat utama bisa dicetak |

---

## 5. Supaya hasilnya bagus

1. **Sebutkan tujuan akhirnya.** "Untuk mobile game" dan "untuk poster produk" menghasilkan model yang sangat berbeda.
2. **Untuk foto → model:** pakai foto objek tunggal, latar polos, cahaya rata, objek tidak terpotong. Untuk objek penting, kirim 3–4 sisi (depan dulu).
3. **Karakter yang mau di-rig:** minta pose T atau A, jangan pose duduk/berpegangan, dan pastikan tangan-kaki tidak menempel ke badan.
4. **Untuk cetak 3D:** minta "tanpa tekstur", lalu cek cetak dulu (gratis) sebelum memperbaiki.
5. **Simpan cepat.** File kedaluwarsa dalam hitungan hari.

---

## 6. Pertanyaan yang sering muncul

**Kredit saya habis padahal task gagal?** Task yang `FAILED` di-refund otomatis. Cek `meshy balance get`; kalau tetap berkurang, biasanya ada task lain yang berhasil di waktu yang sama.

**Kenapa hasilnya beda dari bayangan saya?** Prompt tekstur maksimal 800 karakter, dan model tidak membaca maksud — sebutkan material, warna, gaya ("kayu tua, pita besi, bergaya kartun"). Untuk kemiripan bentuk, kirim gambar referensi.

**Boleh saya pakai hasilnya untuk komersial?** Itu pertanyaan lisensi akun Meshy, bukan teknis — jawabannya ada di syarat layanan Meshy. Untuk keputusan bisnis, lihat `docs/03-untuk-owner.md`.

**Kenapa saya tidak bisa membuat model?** Akun Free hanya bisa memakai jalur MCP server; membuat task lewat CLI/API butuh plan Pro atau lebih tinggi. Error `402 plan_upgrade_required` artinya ini.

**File saya hilang setelah beberapa hari.** Retensi API adalah 3 hari (14 hari untuk tim Studio). Minta file disimpan ke disk setiap kali task selesai.
