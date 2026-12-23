# Untuk Owner — biaya, risiko, dan keputusan

Dokumen ini untuk pemilik akun, anggaran, dan tanggung jawab layanan. Isinya angka yang perlu Anda ketahui sebelum menyetujui pekerjaan, bukan cara teknis mengerjakannya (itu di `02-untuk-programmer.md`).

> Semua harga dalam **kredit Meshy**, bukan rupiah. Nilai rupiah per kredit bergantung plan dan kurs pembelian kredit Anda; dokumen ini tidak mengasumsikan harga jual.

---

## 1. Plan: apa yang terbuka di tiap tingkat

| | Free | Pro | Studio | Enterprise |
|---|---|---|---|---|
| Generate lewat API/CLI | **tidak** (`402`) | ya | ya | ya |
| Generate lewat MCP server | ya | ya | ya | ya |
| Task konkuren (antrean) | — | 10 | 60 | 100 (bisa custom) |
| Request per detik | — | 20 | 20 | 100 |
| Retensi file API | 3 hari | 3 hari | 3 hari (14 untuk Text to 3D) | tanpa batas |
| Metadata biaya (`X-Meshy-Metadata`) | diabaikan | diabaikan | dibaca | dibaca |

Konsekuensi praktis: **akun Free tidak bisa dipakai untuk produksi otomatis**, hanya untuk uji coba lewat MCP.

---

## 2. Biaya per pekerjaan (kredit)

| Pekerjaan | Rincian | Total |
|---|---|---|
| Aset low-poly game | Image to 3D | 20 |
| Render produk / aset hero | Image to 3D | 30 (35 dengan tekstur 8K) |
| Aset dengan versi detail + low-poly | Image to 3D + low-poly + retexture low-poly | 40 (50 kalau versi low-poly ikut ditekstur) |
| Karakter game siap animasi | model 15 + rig 5 + 3 animasi ×3 | 29 (30 dengan cek rig) |
| Objek nyata dari 2–4 foto | Multi-Image to 3D | 30 (35 dengan 8K) |
| Draf cepat / iterasi massal | Image to 3D | 15 per draf |
| Model siap cetak satu warna | model tanpa tekstur 20 + cek gratis | 20 (31 kalau perlu perbaikan + konversi) |
| Model siap cetak berwarna | model 20 + retexture 10 + 3MF 10 | 40 (50 kalau perlu perbaikan) |
| Relief laser/CNC | Relief | 20 |

Harga satuan penting: remesh 5, unwrap UV 5, konversi 1, resize 1, edit bentuk 20, retexture 10 (15 untuk 8K), rigging 5, animasi 3 per aksi, cek cetak **gratis**, perbaikan cetak 10, split 10, multi-warna 10, gambar 3–12.

**Hal yang menghemat:** cek cetak gratis — selalu jalankan sebelum bayar perbaikan. Task gagal otomatis di-refund.

**Hal yang membakar anggaran:** membuat ulang task setelah timeout (dua tagihan untuk satu aset), memakai `geometry_resolution: "4k"` untuk pekerjaan cetak (gagal cek cetak, harus ulang), dan estimasi low-poly lewat remesh model 7.5 alih-alih memilih model Smart Topology sejak awal.

---

## 3. Risiko yang harus diputuskan sekarang

| Risiko | Kenapa penting | Mitigasi yang terbukti |
|---|---|---|
| **File hilang** | Retensi API 3 hari (14 untuk Text to 3D di Studio) | Wajibkan unduh otomatis setiap task selesai ke storage sendiri |
| **Model tidak muncul di web app** | Model buatan CLI/API hidup di jalur task, bukan workspace web | Jangan janjikan klien bahwa mereka bisa melihatnya di akun Meshy |
| **Kredit bocor** | Tanpa batas per kunci/tim, satu loop bug bisa menghabiskan saldo | Batas kredit per API key + monitoring `/usage/tasks` + alert harian |
| **Moderasi memblokir input** | Prompt/gambar tertentu ditolak (`403 moderation_blocked_*`) | SOP: ganti input, jangan ulangi request yang sama |
| **Kualitas tidak konsisten** | Model `latest` berpindah versi saat Meshy merilis model baru | Kunci nama model (`meshy-7.5`, bukan `latest`) untuk hasil yang bisa diulang |
| **Ketergantungan satu vendor** | Harga, model, dan API bisa berubah; v1 dimatikan 15 Mar 2027 | Simpan aset sumber (GLB) dan parameter task, bukan hanya hasil akhir |
| **Kepatuhan & IP** | Aset bisa menyerupai merek/karakter berhak cipta | Tinjau prompt yang menyebut merek; moderasi bukan jaminan hukum |

---

## 4. Kebijakan data dan akun

- Akun Meshy adalah **akun pemilik layanan**, satu per tenant/klien. Jangan berbagi kunci antar klien: usage dan biaya akan bercampur dan tidak bisa direkonsiliasi.
- Kunci API disimpan di secret manager, tidak pernah di chat, dokumen, atau commit.
- Akses agent (MCP/OAuth) bisa dicabut kapan saja di **Account settings → Authorized Apps → Revoke** (berlaku ±15 menit). Kunci API dicabut di halaman API Keys. Lakukan ini saat klien berhenti berlangganan.
- Simpan `task_id` dan parameter setiap pekerjaan. Itu satu-satunya cara mereproduksi aset setelah file kedaluwarsa.
- Hak komersial atas hasil mengikuti syarat layanan Meshy, bukan dokumen ini. Untuk klien korporat, sertakan rujukan ke syarat resmi di kontrak.

---

## 5. Operasional: angka yang dipakai untuk janji ke klien

| Hal | Angka |
|---|---|
| Waktu model dari gambar (median) | ±40 detik (mesh), ±30 detik tambahan untuk tekstur 2K |
| Waktu task Smart Topology | 3–15 detik |
| Batas aman satu task | tunggu sampai 60 menit sebelum dinyatakan gagal |
| Antrean bersamaan | 10 (Pro) / 60 (Studio) — di atas itu `429 pending_task_limit_reached` |
| Request per detik | 20 (Pro/Studio) / 100 (Enterprise) |

Kalau SLA klien menuntut lebih dari 10 model bersamaan, itu keputusan plan (Studio), bukan optimasi kode.

---

## 6. Checklist sebelum menerima pekerjaan klien

- [ ] Plan akun mencukupi volume (Pro untuk pilot, Studio untuk produksi berjalan)
- [ ] Saldo kredit ≥ 2× estimasi pekerjaan (ruang untuk revisi)
- [ ] Batas kredit per kunci sudah disetel dan dipantau
- [ ] Alur simpan file otomatis sudah aktif (bukan manual)
- [ ] Nama model dikunci (bukan `latest`) untuk hasil yang bisa diulang
- [ ] SOP moderasi & revisi tertulis: berapa kali revisi termasuk, apa yang dianggap input tidak layak
- [ ] Klien paham file mentah diserahkan (GLB/FBX/3MF), bukan akun Meshy
- [ ] Rujukan syarat layanan Meshy masuk ke kontrak (IP & komersial)
- [ ] Jalur keluar jelas: aset sumber tersimpan, akun bisa dicabut, tidak ada kunci tertinggal

---

## 7. Kapan harus menolak pekerjaan

- Klien meminta tiruan karakter/merek berbayar — moderasi akan menolak, dan risiko hukumnya nyata.
- Klien meminta SLA "selamanya online" tanpa biaya plan bulanan; API ini berbayar per task.
- Kebutuhan sebenarnya adalah gantungan kunci/figur dari foto (Creative Lab) — jalur berbeda, harga berbeda (6 + 30 kredit per produk), dan hanya lewat CLI dengan API key.
- Volume tak terbatas pada akun Free — tidak mungkin, generate API/CLI terkunci.

---

## 8. Rujukan otoritatif

- Harga: `https://docs.meshy.ai/api/pricing`
- Model: `https://docs.meshy.ai/api/v2/models`
- Retensi aset: `https://docs.meshy.ai/api/v2/asset-retention`
- Batas laju: `https://docs.meshy.ai/api/v2/rate-limits`
- Perubahan v1 → v2: `https://docs.meshy.ai/api/migrate-to-v2`
- Status layanan: `https://status.meshy.ai`
