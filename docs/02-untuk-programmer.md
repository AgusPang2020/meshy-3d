# Untuk Programmer — integrasi Meshy API v2

Semua yang di sini sudah dicocokkan dengan dokumentasi resmi Meshy API v2 dan `meshy-cli` 1.2.0. Kalau ragu, sumber otoritatifnya: `https://docs.meshy.ai/api/v2/openapi.yaml` dan `meshy schema <command>`.

---

## 1. Tiga jalur, pilih satu

| | CLI `meshy` | Remote MCP `https://mcp.meshy.ai/mcp` | REST API v2 |
|---|---|---|---|
| Untuk apa | agent/otomasi di shell, CI | agent tanpa akses shell, akun Free | backend, app, pipeline |
| Auth | sign-in device code atau `MESHY_API_KEY` | OAuth atau Bearer key | Bearer key saja |
| Simpan file ke disk | ya (`-o`) | tidak (dapat link) | tidak |
| Generate di plan Free | tidak (`402`) | ya | tidak |
| Cakupan | semua endpoint | sebagian (tanpa print prep, UV unwrap, Creative Lab) | semua |

Untuk integrasi produksi: **API v2 langsung**. Untuk pekerjaan sekali jadi di sesi agent: **CLI**. MCP hanya kalau host tidak bisa menjalankan Node atau akunnya Free.

```bash
npm install -g meshy-cli      # Node.js 22/24; jangan pakai --omit=optional
meshy --version               # 1.0+ = API v2, 0.x = API v1 (jangan dipakai)
meshy doctor                  # cek setup tanpa memanggil API
```

---

## 2. Autentikasi

```
Authorization: Bearer msy_...
```

- Kunci dibuat di `https://www.meshy.ai/developers/keys`. Jangan pernah dipanggil dari JavaScript di browser — kuncinya terekspos.
- Membuat task butuh plan **Pro atau lebih tinggi**; Free → `402 plan_upgrade_required`.
- Kunci bisa dibatasi permission. Yang dipakai untuk melihat identitas: `GET /openapi/oauth/userinfo` (di luar `/v2/`, butuh kunci full-permission) → `sub`, `plan`.
- Untuk agent: simpan di `MESHY_API_KEY`, jangan pernah menempelkan kunci di chat atau commit.

---

## 3. Model mental: semua task itu async

```
POST /openapi/v2/<endpoint>   → 202 + task object (status PENDING, output null)
                                  header: Location, Retry-After
GET  /openapi/v2/tasks/{id}   → task object (IN_PROGRESS + progress, lalu SUCCEEDED)
                                  patuhi Retry-After tiap poll (default 5 s)
output                        → URL bertanda tangan, kedaluwarsa
```

Aturan yang tidak boleh dilanggar:

1. **Hasil tidak ada di response create.** Hanya task. Hasil muncul di `output` setelah `SUCCEEDED`.
2. **Hanya satu rute baca untuk semua tipe task**: `/openapi/v2/tasks/{id}`. Rute v1 seperti `GET /openapi/v2/image-to-3d/{id}` → `404 route_not_found`.
3. **Jangan kirim ulang create setelah timeout.** Create kedua = task kedua = kredit kedua. Cari dulu di `GET /openapi/v2/tasks?type=<type>`, atau pakai `--operation-id` (CLI) / `request_id` (MCP) untuk replay hasil.
4. **Unduh sebelum `expires_at`**: 3 hari setelah selesai, 14 hari untuk task Text to 3D di tim Studio, tak kedaluwarsa di Enterprise.
5. **Cabang pada `code`/`type`, jangan pada `message`.**

### Contoh Python (pola resmi, disederhanakan)

```python
import os, time, requests

API = "https://api.meshy.ai/openapi/v2"
H = {"Authorization": f"Bearer {os.environ['MESHY_API_KEY']}"}

r = requests.post(f"{API}/text-to-3d", headers=H, timeout=60,
                  json={"prompt": "a wooden treasure chest with iron bands",
                        "texture_model": "meshy-7"})
r.raise_for_status()
task = r.json()

while task["status"] not in ("SUCCEEDED", "FAILED", "CANCELED"):
    time.sleep(int(r.headers.get("Retry-After", 5)))
    r = requests.get(f"{API}/tasks/{task['id']}", headers=H, timeout=30)
    r.raise_for_status()
    task = r.json()

if task["status"] != "SUCCEEDED":
    raise SystemExit(f"{task['status']}: {(task['task_error'] or {}).get('message')}")

glb = requests.get(task["output"]["model_urls"]["glb"], timeout=300)
open("model.glb", "wb").write(glb.content)
```

Batasi loop dengan jam dinding (anjuran dokumentasi: tunggu sampai 60 menit). Task tetap berjalan walau klien berhenti menunggu.

---

## 4. Endpoint yang akan Anda pakai

| Kebutuhan | Endpoint | Param wajib |
|---|---|---|
| Model dari teks | `POST /openapi/v2/text-to-3d` | `prompt`, dan `texture_model` kalau bertekstur |
| Model dari 1 foto | `POST /openapi/v2/image-to-3d` | `image_url` **atau** `input_task_id` |
| Model dari 1–4 foto | `POST /openapi/v2/multi-image-to-3d` | `image_urls` (foto depan pertama) |
| Tekstur ulang | `POST /openapi/v2/retexture` | `input_task_id`/`model_url` + `texture_model` |
| Ubah bentuk dari kalimat | `POST /openapi/v2/model-edit` | `prompt` + input |
| Remesh / unwrap UV | `POST /openapi/v2/remesh`, `/uv-unwrap` | input |
| Konversi / skala | `POST /openapi/v2/convert` (`target_formats` wajib), `/resize` | input |
| Rigging + cek | `POST /openapi/v2/rigging`, `/rigging/check` | `input_task_id` |
| Animasi | `POST /openapi/v2/animations` | `rig_task_id` + tepat satu dari `action_id`/`action_ids`/`motion_task_id` |
| Motion dari teks / video | `POST /openapi/v2/text-to-motion`, `/video-to-motion` | `prompt` + `duration` (2–10 s, langkah 0,5) / `video_url` |
| Cetak 3D | `POST /openapi/v2/print/analyze` (gratis), `/print/repair`, `/print/split`, `/print/multi-color` | input |
| Relief | `POST /openapi/v2/relief` | `image_url` |
| Gambar | `POST /openapi/v2/text-to-image`, `/image-to-image` | `ai_model` + `prompt` |
| Baca/daftar/stream/hapus tugas | `GET /openapi/v2/tasks/{id}`, `?type=`, `/{id}/stream`, `DELETE /{id}` | — |
| Kredit & pemakaian | `GET /openapi/v2/balance`, `/usage/tasks` | — |

**Aturan rantai antar-task:** endpoint hilir mengambil `input_task_id` (task milik Anda, `SUCCEEDED`) **atau** `model_url` — bukan keduanya (`400 parameters_conflict`). Memakai `input_task_id` mempertahankan UV, quad, dan normal map; mengunduh lalu mengunggah ulang URL menghilangkannya.

**Pemilihan model** (`ai_model` = geometri, `texture_model` = cat) — pasangan yang aman:

| Kasus | `ai_model` | `texture_model` |
|---|---|---|
| Aset hero / render produk | `meshy-7.5` | `meshy-7` |
| Low-poly game, ada budget segitiga | `meshy-t3-preview` atau `meshy-smart-topology-latest` + `target_polycount` | `meshy-n1` |
| Karakter untuk di-rig | `meshy-t2.5` | `meshy-n1` |
| Perlu quad untuk diedit di Blender | `meshy-t3-preview` | `meshy-n1` (2K) / `meshy-7` (PBR) |
| Siap cetak | `meshy-7.5` + `should_texture: false` | — |
| Draf murah | `meshy-6-lite` | `meshy-6-lite` |

`texture_model` **tidak punya default**: request bertekstur tanpa itu → `400`. Kombinasi yang tidak didukung model (mis. `enable_pbr: true` atau `texture_resolution: "4k"` dengan `meshy-n1`) juga `400`.

---

## 5. Penanganan error

Bentuk: `{"type","code","message","doc_url","param"?}`.

| HTTP | `code` yang penting | Tindakan |
|---|---|---|
| 400 | `parameter_missing`, `parameter_unknown`, `parameter_invalid_value`, `parameters_conflict` | perbaiki request; `param` menunjuk field-nya |
| 400/404 | `input_task_not_ready`, `input_task_expired`, `input_download_failed` | tunggu/ulang input; URL harus publik |
| 402 | `insufficient_credits`, `credit_limit_reached`, `plan_upgrade_required` | jangan retry — top up / upgrade |
| 403 | `ip_not_authorized`, `scope_not_granted`, `moderation_blocked_*` | allowlist / permission / ganti input |
| 404 | `task_not_found`, `route_not_found` | ID salah atau rute v1 |
| 409 | `task_in_progress` | tunggu status final sebelum hapus |
| 429 | `rate_limit_exceeded` (+`Retry-After`), `pending_task_limit_reached` (tanpa header) | tunggu; turunkan konkurensi |
| 5xx | `internal_error`, `service_unavailable` | backoff lalu retry |

Task yang gagal punya `task_error.type` ∈ `invalid_input` (perbaiki input), `timeout`, `service_unavailable`, `server_error` (boleh retry task baru). Kredit task gagal dikembalikan.

**Rate limit:** 20 request/detik (100 Enterprise); task konkuren (`PENDING`+`IN_PROGRESS`) 10 di Pro, 60 di Studio, 100 di Enterprise — dibagi per tim, bukan per kunci.

---

## 6. Webhook (jangan polling kalau volume besar)

- Set versi payload ke v2 di `https://www.meshy.ai/developers/webhooks`; setiap kiriman membawa task object penuh + header `Meshy-Webhook-Version: v2`.
- Balas di bawah 400 dalam ±25 detik (simpan dulu, proses belakangan) atau kiriman dianggap gagal: retry sampai 4× untuk update `IN_PROGRESS`, sampai 9× untuk status final; 20 kegagalan beruntun bisa menonaktifkan webhook.
- **Idempoten wajib**: kiriman bisa datang tidak berurutan atau ganda. Dedupe pada pasangan (`id`, `status`).

## 7. Metadata, usage, retensi

- Tag task untuk rekonsiliasi biaya: header `X-Meshy-Metadata: user=alex@example.com,team=fab` (≤64 pasangan, ≤8.192 byte). Hanya dibaca untuk kunci tim Studio/Enterprise; Creative Lab mengabaikannya.
- `GET /openapi/v2/usage/tasks` → `{data, has_more}`; filter `start_time`, `end_time`, `endpoints`, `status`, `sources` (`api`|`web`|`agent`), `page_size` (1–100). Field berguna: `consumed_credits`, `endpoint`, `metadata`, `task_id`.
- Hasil task adalah URL bertanda tangan; setelah `expires_at` mati. Simpan ke object storage Anda sendiri dan catat `expires_at`.

---

## 8. Kalau memakai CLI di pipeline

```bash
meshy text-to-3d create --prompt "a cactus" --texture-model meshy-7 --format json \
  | jq -r .result.submission.task_id
meshy tasks wait "$ID" --timeout 3600 -o out/ --format json
```

- Output JSON: `{"schema_version":"meshy.cli/v2","ok":...,"result":{"task":...,"submission":{...}},"error":...,"warnings":[],"meta":{...}}`.
- `ok` = perintah berhasil dijalankan, bukan task berhasil. Status task ada di `result.task.status`.
- **Exit code**: 0 sukses · 1 task gagal · 2 flag salah · 3 auth · 4 ditolak API · 5 tidak ditemukan · 6 rate limit · 7 jaringan · 8 timeout (task tetap jalan) · 9 kredit/plan · 10 create terkirim tapi hasil tak diketahui (**jangan** create ulang) · 130 Ctrl-C.
- Di CI: set `MESHY_API_KEY` sebagai secret repo; `meshy doctor` dulu, baru create.
- Kunci reproduksibilitas: `MESHY_CATALOG=embedded` supaya daftar command tidak berubah antar-run.

---

## 9. Wiring MCP di Hermes (opsional)

Server: `https://mcp.meshy.ai/mcp` (Streamable HTTP). Untuk akun Free, ini satu-satunya jalur yang bisa generate.

```yaml
mcp_servers:
  meshy:
    url: "https://mcp.meshy.ai/mcp"
    headers:
      Authorization: "Bearer msy_..."
```

Catatan: kunci dengan IP allowlist ditolak (`403 ip_not_authorized`); tool muncul sebagai `mcp_meshy_<tool>` setelah restart; `get_task` menerima `wait_seconds` hingga 45; tools generasi menerima `request_id` (UUID yang sama dalam 30 hari = task pertama, tanpa biaya ulang). Upload file: `create_upload` → PUT, gambar ≤20 MB, model ≤100 MiB, unggah dalam 15 menit, pakai dalam 24 jam.

---

## 10. Checklist integrasi

- [ ] Kunci API disimpan di secret manager, bukan kode/chat
- [ ] Loop poll menghormati `Retry-After` dan punya batas waktu
- [ ] Idempoten pada create (cari task dulu sebelum retry; `request_id`/`--operation-id`)
- [ ] Unduhan + `expires_at` dicatat; file dipindah ke storage sendiri
- [ ] Retry hanya untuk `429`/5xx/`timeout`/`service_unavailable`/`server_error`
- [ ] Dedupe webhook pada (`id`, `status`)
- [ ] Test di plan yang benar (Free akan `402` di CLI/API)
- [ ] Rekonsiliasi biaya dari `/usage/tasks` + `X-Meshy-Metadata`
- [ ] `texture_model` selalu eksplisit; tidak ada pasangan model yang saling bertentangan
- [ ] Semua path `/openapi/v2/`; tidak ada rute baca v1
