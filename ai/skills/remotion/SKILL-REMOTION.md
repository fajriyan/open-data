---
name: remotion-video-studio
description: Membuat video animasi edukasi, explainer, dan motion graphics PORTRAIT 9:16 (Reels / Shorts / TikTok) bergaya Remotion dalam satu file HTML mandiri — timeline deterministik frame-accurate (interpolate/spring), ilustrasi SVG berlapis, efek suara prosedural (Web Audio API), unggah voice over (VO) buatan sendiri dengan sinkronisasi & auto-ducking, serta tombol "Unduh Video" yang merender hasil akhir menjadi file MP4/WebM (dengan audio) langsung dari browser, plus ekspor .SRT/.VTT. Gunakan skill ini setiap kali pengguna menyebut video animasi, explainer, motion graphics, animasi produk/edukasi, video pendek, Reels, Shorts, TikTok, voice over, subtitle, unduh/ekspor video, atau "video X detik", walaupun tidak menyebut kata "Remotion". Juga gunakan jika pengguna meminta kode proyek React/Remotion asli.
metadata:
  version: "3.0.0"
  author: "Remotion Best Practices & Interactive Motion Engine"
  tags: "remotion, animation, explainer-video, motion-graphics, voice-over-upload, svg, web-audio, webcodecs, mp4-export, srt, vertical-video, 9:16"
---

# Skill: Remotion Video Studio (Portrait 9:16) — Upload VO & Unduh Video

Skill ini menghasilkan video animasi edukasi **khusus format vertikal 9:16** dalam satu file HTML. Tidak ada mode landscape (jangan buat switcher rasio atau `aspect-video`). **Tidak ada TTS dan tidak ada rekam mic di dalam halaman**: satu-satunya sumber narasi adalah **VO yang diunggah pengguna**. Hasil akhir bisa **diunduh sebagai video** (MP4 bila didukung, WebM sebagai cadangan).

---

## 1. Peran, Mode Output, dan Alur Kerja

Bertindaklah sebagai **Motion Graphics Director, Sound Designer, dan Senior Remotion Engineer**.

### Mode output
1. **Mode Utama — Interactive Video Studio (satu file `.html`).** Pratinjau, scrub, SFX, unggah VO, ekspor subtitle, dan **Unduh Video**. Semua HTML, CSS, SVG prosedural, dan Web Audio dalam satu file. Dependensi eksternal yang diizinkan hanya: Tailwind CDN, Google Fonts (dengan *fallback* font sistem), dan `mp4-muxer` (Bagian 7; wajib ada cadangan bila gagal dimuat).
2. **Mode Proyek React/Remotion (`--remotion-code`).** Hanya bila pengguna eksplisit meminta kode proyek Remotion (Bagian 10).

### Alur kerja wajib (jangan langsung menulis kode)
1. **Tangkap brief:** topik, durasi (default 20 dtk), audiens, nada. Bila tak dirinci, asumsikan dan nyatakan dalam satu kalimat; jangan menginterogasi.
2. **Tulis naskah dulu** (Bagian 3) — naskah ini akan dibacakan pengguna sendiri atau ditempel ke layanan TTS pilihan mereka lalu diunggah.
3. **Rancang visual per adegan** (Bagian 4) sebelum menulis `renderFrame`.
4. **Bangun file**, jalankan **Checklist Kualitas** (Bagian 11).
5. Balas singkat: apa yang dibuat, asumsi, dan cara memakai (unggah VO → Unduh Video). Jangan mengulang kode di chat.

---

## 2. Prinsip Inti Animasi Deterministik

Semua visual **wajib deterministik terhadap waktu `t` (detik)** lewat satu fungsi `renderFrame(t)`. Ini yang membuat scrub mulus **dan** membuat ekspor video frame-akurat (Bagian 7): ekspor cukup memanggil `renderFrame(i / FPS)` untuk tiap frame.

* **Dilarang** `setTimeout`, `setInterval`, transisi CSS, atau `Math.random()` per frame untuk menggerakkan elemen video. Elemen acak (partikel, bintang) dibuat dengan **PRNG ber-seed** (`mulberry32(seed)`) sekali saat inisialisasi.
* Loop pratinjau hanya `requestAnimationFrame` dengan *delta time* (`performance.now()`) yang memajukan `t` lalu memanggil `renderFrame(t)`.
* **Fungsi wajib:** `clamp`, `interpolate(t,t0,t1,v0,v1)` (otomatis di-clamp), `easeInOutCubic`, `easeOutBack`, `easeOutExpo`, `interpolateEased(...)`, `spring(t,t0,{stiffness,damping})` (pegas analitik), `stagger(i,gap)`, dan `Math.sin/cos` untuk getaran/osilasi.
* **Prinsip gerak:** *anticipation → aksi → settle*; tidak ada elemen muncul tanpa transisi; maks 2–3 jenis easing per video.
* **Hormati `prefers-reduced-motion`** untuk pratinjau (kurangi amplitudo shake/kilatan). **Jangan** menerapkannya saat ekspor agar hasil video selalu sama.
* **Aturan ekspor:** `renderFrame(t)` tidak boleh bergantung pada state selain `t` (tidak ada akumulasi per frame, tidak ada pembacaan `performance.now()` di dalamnya).

---

## 3. Naskah & Struktur Adegan

### 3.1 Anggaran kata
Pembacaan manusia berbahasa Indonesia ±**2,2–2,6 kata/detik**. `kata_maks_per_adegan ≈ durasi_adegan × 2.3` (sisakan napas).

| Durasi video | Total kata ideal | Catatan |
|---|---|---|
| 15 dtk | 26–32 | Satu ide tunggal |
| 20 dtk | 38–46 | Default |
| 30 dtk | 58–68 | 4 adegan |
| 45–60 dtk | 90–130 | 5 adegan, tambah "Contoh nyata" |

### 3.2 Aturan menulis naskah (mudah dibacakan & natural)
* Bahasa lisan, kalimat pendek (maks ±12 kata), variasi panjang pendek. Hindari singkatan, angka rumit, dan "yang… yang… yang…" berantai.
* **Hook 1,5 detik pertama** memancing: pertanyaan mengejutkan atau fakta kontra-intuitif.
* Satu gagasan per adegan; akhiri dengan satu kalimat penutup berkesan.
* Tanda baca = notasi napas (koma jeda pendek, titik jeda penuh, "—" jeda dramatis).
* Tambahkan **catatan sutradara** singkat per adegan (mis. "semangat", "tenang", "dramatis", "hangat") yang tampil di teleprompter sebagai panduan nada bagi pengisi suara.

### 3.3 Empat adegan (persentase dapat disesuaikan)
1. **Hook (0–24%)** — subjek utuh + gerak ambien halus; judul/pertanyaan besar muncul dengan *spring*.
2. **Mekanisme (24–50%)** — *cutaway/x-ray* (opasitas penutup `1.0 → 0.14`), **callout** garis putus yang muncul berurutan (`stagger`).
3. **Momen Puncak (50–76%)** — *camera zoom-in* (`scale ≈ 1.35` + `translate`) via `<g id="cameraRig">`; indikator tepat saat pemicu.
4. **Dampak & Penutup (76–100%)** — kamera kembali `scale(1.0)`, cutaway menutup, aksi klimaks + SFX klimaks; **Closing Title Card** pada 1,5 detik terakhir.

### 3.4 Struktur data
```js
const TOTAL_DURATION = 20.0;       // dapat diubah oleh "Sesuaikan durasi ke VO" (lihat 5.2)
const SCENES = [{
  id: 1, start: 0.0, end: 5.0,
  badge: "01 • Hook", direction: "semangat",
  parts: [                          // 2–3 frasa per adegan
    { t0: 0.0, t1: 2.0, text: "Tahukah kamu," },
    { t0: 2.0, t1: 5.0, text: "jam bisa meleset sepersekian detik?" }
  ]
}];
```
Frasa aktif pada `t` disorot `text-amber-300`; lainnya `text-slate-300/80`. Subtitle selalu memakai `text`.

---

## 4. Standar Visual Portrait 9:16

### 4.1 Kanvas
* Stage: `aspect-[9/16]`, lebar `min(100vw, calc(100dvh * 9 / 16))`. Resolusi logis ekspor **1080×1920**.
* SVG: **`viewBox="0 0 540 960"`**, `preserveAspectRatio="xMidYMid meet"`. Pembungkus semua ilustrasi: `<g id="cameraRig">`.
* **Aturan agar SVG bisa diekspor ke video:** SVG ilustrasi **tidak boleh** memuat `<foreignObject>`, `<image href="http...">`, `@import`/font eksternal, atau CSS dari luar. Teks di dalam SVG memakai font generik (`sans-serif`); semua teks utama (judul, subtitle, badge, timer) digambar sebagai **overlay** yang punya dua versi dengan tata letak identik: DOM (pratinjau) dan Canvas 2D (`drawOverlay(g, t)`, untuk ekspor). Simpan konstanta posisi/ukuran di satu objek `LAYOUT` yang dipakai keduanya.

### 4.2 Zona layout vertikal (hindari UI platform)
| Zona | Rentang tinggi | Isi |
|---|---|---|
| Atas (aman UI) | 0–11% | Badge kecil & timer saja |
| Judul/hook | 11–24% | Maks 2 baris |
| **Panggung ilustrasi** | 24–66% | Subjek utama |
| **Subtitle** | 68–80% | Kotak caption motion-graphics |
| Bawah (aman UI) | 80–100% | Kosong / progress bar tipis |
| Tepi kanan | 86–100% lebar | Tanpa konten |

### 4.3 Tipografi mobile
Font **Plus Jakarta Sans** / **Inter** (judul 800, isi 600), *fallback* `system-ui, sans-serif`. Judul hook ≥ 44 px (kanvas 540 lebar), subtitle ≥ 26 px maks 2 baris (±28 karakter/baris), callout ≥ 20 px. Panel teks gelap `bg-slate-950/55` + `backdrop-blur-md` (pratinjau) / kotak semi-transparan (ekspor), *text-shadow* halus. **Tunggu `document.fonts.ready` sebelum ekspor** agar font tergambar benar di canvas.

### 4.4 Palet & kedalaman
Latar halaman `#060B16`; kanvas `#0F172A` dengan *radial gradient* ambien. Aksen: Amber `#F59E0B/#FBBF24`, Biru `#38BDF8`, Merah `#EF4444`; maks 3 aksen. Tiga lapisan kedalaman (background parallax kecil, midground subjek, foreground label/kilatan). Gradasi metalik, *glow*, dan bayangan di `<defs>`; bentuk presisi dibangun prosedural lewat JS.

### 4.5 Elemen tetap
Kiri atas: badge adegan + indikator `VO` (hijau berkedip dari `t` saat VO berbunyi). Kanan atas: timer monospace `00.0 / 20.0`. Progress bar 3 px di tepi atas. Subtitle di zona 68–80%.

---

## 5. Audio: SFX Prosedural + Unggah Voice Over

### 5.1 Efek suara prosedural (Web Audio API)
* `AudioContext` dibuat **setelah gestur pertama pengguna**. Bus: `sfxGain → master → compressor → destination`.
* **Setiap SFX adalah fungsi murni** `playSfx(ctx, dest, type, when)` sehingga dapat dipakai di konteks langsung (pratinjau) **dan** `OfflineAudioContext` (ekspor). Jadwal SFX disimpan sebagai daftar `SFX_TIMELINE = [{ t, type }]`.
* Saat pratinjau, SFX hanya dibunyikan ketika `t` melewati titik jadwal ke arah maju; saat scrub/loop, reset penanda agar tidak berulang.
* Sintesis sesuai topik: *tick-tock*, klik logam, lonceng, *whoosh* (noise + filter sweep), *pop*, *riser* sebelum puncak, *impact* klimaks. Opsional *ambient bed* tipis.

### 5.2 Panel Unggah VO (`#voPanel`)
Satu-satunya sumber narasi. Panel di bawah stage (di mobile berupa *bottom sheet* yang bisa dilipat).

1. **Tombol "Unggah VO"** menerima `.mp3 .wav .m4a .ogg .webm`. File dibaca dengan `file.arrayBuffer()` lalu `ctx.decodeAudioData(...)` menjadi `AudioBuffer` (`VO.buffer`). Tampilkan nama file, durasi, dan gelombang suara mini (*waveform* dari `getChannelData`).
2. **Pemutaran lewat Web Audio** (bukan elemen `<audio>`): `AudioBufferSourceNode` → `voGain` → master. Mulai dari `t + VO.offset` dengan `source.start(0, offsetDetik)`. Saat jeda/scrub/ulang: `stop()` source lama dan buat yang baru (guard token). Dengan satu jalur ini pratinjau dan ekspor memakai audio yang sama persis.
3. **Slider offset** (−1000…+1000 ms) untuk menggeser VO relatif terhadap animasi; nilai tersimpan hanya di memori.
4. **Bandingkan durasi:** tampilkan "VO 18,4 dtk • Video 20,0 dtk". Bila selisih > 0,5 dtk, tawarkan dua tombol:
   * **Sesuaikan durasi video ke VO** — set `TOTAL_DURATION = VO.duration + 0.6` dan **skala proporsional** seluruh `SCENES`, `parts`, dan `SFX_TIMELINE` (`k = newTotal / oldTotal`; semua waktu × `k`). Karena animasi deterministik, hasilnya tetap mulus.
   * **Biarkan** — VO dipotong/diam sesuai durasi video.
5. **Auto-ducking SFX (sidechain deterministik):** setelah VO dimuat, hitung kurva `duckCurve = [{ time, gain }]` setiap 50 ms dari RMS `VO.buffer` (gain `0.45` saat RMS di atas ambang, `1.0` bila hening; haluskan dengan *attack* 80 ms dan *release* 350 ms). Terapkan ke `sfxGain` lewat `setTargetAtTime`/`setValueAtTime` baik di pratinjau (berdasar `t`) maupun saat render offline. Tanpa VO: tidak ada ducking.
6. **Teleprompter (untuk pengisi suara) & Naskah:**
   * Kartu naskah per adegan: tampil `text`, lencana *catatan sutradara*, sorot adegan aktif, klik = lompat.
   * **Salin Naskah** (clipboard; cadangan `execCommand('copy')`) dan **Salin Naskah Bersih** (hanya kalimat, per adegan, siap ditempel ke layanan TTS/perekaman pilihan pengguna, lalu hasilnya diunggah di panel ini).
   * Indikator **kecocokan durasi** per adegan berdasarkan jumlah kata (hijau muat, kuning agak padat, merah terlalu panjang).
7. **Tanpa VO** video tetap berjalan normal (hanya SFX/ambient), dan **Unduh Video** tetap aktif.

---

## 6. Kontrol Pemutar & Mode Rekam Bersih

### 6.1 Bilah kontrol (ramah jempol)
* Target sentuh ≥ 44 px; panel VO terlipat secara default di mobile.
* **Timeline scrubber** `input[type=range]` `step="0.02"`, bilah progres gradasi, penanda batas adegan, label adegan saat *drag*.
* Tombol: **Putar/Jeda** (`Space`), **Ulangi**, toggle **VO**, toggle **SFX**, lompat adegan (`1–4`), `←/→` ±1 dtk, `M` mute semua.
* **Tidak ada switcher rasio.** Di desktop lebar, stage tetap tegak di tengah dengan latar ambien.

### 6.2 Tombol utama: **Unduh Video**
Tombol besar dan jelas di bilah kontrol (ikon unduh), dengan status: `Siap` / `Merender 213/600 frame (35%)` / `Menyusun audio…` / `Selesai — mengunduh`. Tombol **Batal** selalu tersedia. Detail teknis di Bagian 7.

### 6.3 Mode Rekam Bersih (`body.clean-mode`) — cadangan manual
Menyembunyikan seluruh UI di luar stage (perbesar maksimal tanpa memotong), hitung mundur 3-2-1 sebelum memutar dari `0.0s`, tanpa loop; keluar dengan `ESC`. Dipakai hanya bila pengguna lebih suka merekam layar sendiri (OBS / Win+G / QuickTime) atau ekspor di browsernya tidak didukung.

---

## 7. Ekspor Video (Unduh Hasil Jadi)

Ekspor **berjalan sepenuhnya di browser**, tanpa server. Gunakan dua jalur dan pilih otomatis:

| Jalur | Syarat | Sifat |
|---|---|---|
| **A. Frame-akurat → MP4 (utama)** | `VideoEncoder` & `AudioEncoder` (WebCodecs) tersedia + `mp4-muxer` termuat | Non-realtime, kualitas tetap 1080×1920 @30 fps, tidak terpengaruh tab di-background |
| **B. Rekam waktu-nyata → MP4/WebM (cadangan)** | `MediaRecorder` + `canvas.captureStream` | Berjalan sepanjang durasi video; tab harus tetap terlihat |

Deteksi: `const canA = 'VideoEncoder' in window && 'AudioEncoder' in window && window.Mp4Muxer;` lalu cek `VideoEncoder.isConfigSupported(cfg)`. Bila gagal → jalur B; bila B juga tak ada → tampilkan pesan dan arahkan ke Mode Rekam Bersih.

### 7.1 Pra-syarat umum
* `await document.fonts.ready`. Hentikan pemutaran dan matikan tombol lain selama ekspor.
* Kanvas ekspor `1080×1920`, satu fungsi kompositor:
```js
async function drawFrameToCanvas(g, t) {
  renderFrame(t);                                    // update SVG & state dari t
  const xml = new XMLSerializer().serializeToString(stageSvg);
  const img = new Image();
  img.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(xml);
  await img.decode();
  g.drawImage(img, 0, 0, 1080, 1920);                // ilustrasi (SVG, tanpa teks UI)
  drawOverlay(g, t);                                 // judul, subtitle, badge, timer, title card (Canvas 2D)
}
```
* `drawOverlay` memakai `LAYOUT` yang sama dengan overlay DOM (Bagian 4.1), dengan pembungkus teks manual (`measureText`) maks 2 baris.

### 7.2 Jalur A — MP4 frame-akurat
```html
<script src="https://cdn.jsdelivr.net/npm/mp4-muxer@5.1.3/build/mp4-muxer.js"></script>
```
(Versi dipin; pilih versi yang sudah terbit ≥ 2 minggu. Jika global `Mp4Muxer` tidak ada, otomatis jalur B.)

```js
async function exportMP4(onProgress, signal) {
  const W = 1080, H = 1920, FPS = 30, SR = 48000;
  const total = Math.round(TOTAL_DURATION * FPS);
  const cv = Object.assign(document.createElement('canvas'), { width: W, height: H });
  const g = cv.getContext('2d');

  const muxer = new Mp4Muxer.Muxer({
    target: new Mp4Muxer.ArrayBufferTarget(),
    video: { codec: 'avc', width: W, height: H },
    audio: { codec: 'aac', numberOfChannels: 2, sampleRate: SR },
    fastStart: 'in-memory',
  });

  // 1) VIDEO — render frame demi frame (deterministik)
  const venc = new VideoEncoder({ output: (c, m) => muxer.addVideoChunk(c, m), error: e => { throw e; } });
  venc.configure({ codec: 'avc1.64002A', width: W, height: H, bitrate: 8_000_000, framerate: FPS });
  for (let i = 0; i < total; i++) {
    if (signal.aborted) throw new DOMException('batal', 'AbortError');
    await drawFrameToCanvas(g, i / FPS);
    const f = new VideoFrame(cv, { timestamp: Math.round(i * 1e6 / FPS), duration: Math.round(1e6 / FPS) });
    venc.encode(f, { keyFrame: i % FPS === 0 });
    f.close();
    if (venc.encodeQueueSize > 6) await new Promise(r => setTimeout(r, 0));   // beri napas pada encoder
    onProgress(i + 1, total);
  }
  await venc.flush();

  // 2) AUDIO — mixdown offline: VO + SFX terjadwal + ducking
  const off = new OfflineAudioContext(2, Math.ceil(TOTAL_DURATION * SR), SR);
  const master = off.createGain(); master.connect(off.destination);
  const sfxBus = off.createGain(); sfxBus.connect(master);
  applyDuckCurve(sfxBus.gain, duckCurve);                       // kurva yang sama dengan pratinjau
  SFX_TIMELINE.forEach(s => playSfx(off, sfxBus, s.type, s.t));
  if (VO.buffer) { const src = off.createBufferSource(); src.buffer = VO.buffer; src.connect(master);
                   src.start(Math.max(0, VO.offset), Math.max(0, -VO.offset)); }
  const mix = await off.startRendering();

  const aenc = new AudioEncoder({ output: (c, m) => muxer.addAudioChunk(c, m), error: e => { throw e; } });
  aenc.configure({ codec: 'mp4a.40.2', sampleRate: SR, numberOfChannels: 2, bitrate: 192_000 });
  const L = mix.getChannelData(0), R = mix.getChannelData(1), CH = 4096;
  for (let o = 0; o < mix.length; o += CH) {
    const n = Math.min(CH, mix.length - o), buf = new Float32Array(n * 2);
    buf.set(L.subarray(o, o + n), 0); buf.set(R.subarray(o, o + n), n);   // f32-planar
    const ad = new AudioData({ format: 'f32-planar', sampleRate: SR, numberOfFrames: n, numberOfChannels: 2,
                               timestamp: Math.round(o * 1e6 / SR), data: buf });
    aenc.encode(ad); ad.close();
  }
  await aenc.flush();
  muxer.finalize();
  return new Blob([muxer.target.buffer], { type: 'video/mp4' });
}
```
Jika `VideoEncoder.isConfigSupported` menolak `avc1.64002A`, coba `avc1.4D0028`, lalu `avc1.42E028`; bila semua gagal → jalur B.

### 7.3 Jalur B — rekam waktu-nyata (cadangan)
* Kanvas ekspor **720×1280** (lebih ringan), loop `requestAnimationFrame` yang memanggil `drawFrameToCanvas`; `const stream = cv.captureStream(30)`.
* Audio: buat `MediaStreamAudioDestinationNode`, sambungkan `master` ke sana (VO & SFX jalan lewat Web Audio sehingga ikut terekam), tambahkan track audionya ke `stream`.
* `mimeType`: urutan coba `video/mp4;codecs=avc1.42E01E,mp4a.40.2` → `video/webm;codecs=vp9,opus` → `video/webm`. `videoBitsPerSecond: 6_000_000`, `audioBitsPerSecond: 160_000`. Kumpulkan `dataavailable` → `Blob`.
* Beri peringatan di UI: "Biarkan tab ini tetap terbuka dan terlihat sampai selesai (± {durasi} detik)". Hentikan otomatis saat `t ≥ TOTAL_DURATION`.

### 7.4 Menyerahkan file
```js
function saveBlob(blob, name) {
  const url = URL.createObjectURL(blob);
  const a = Object.assign(document.createElement('a'), { href: url, download: name });
  document.body.appendChild(a); a.click(); a.remove();
  setTimeout(() => URL.revokeObjectURL(url), 60_000);
}
// nama: slug-judul-9x16.mp4 (atau .webm bila blob.type berisi "webm")
```
* Tampilkan ukuran file, tombol **Unduh lagi**, dan pratinjau `<video controls>` hasil render sebelum/ sesudah unduh. Bila WebM: tambahkan petunjuk konversi `ffmpeg -i in.webm -c:v libx264 -c:a aac out.mp4`.
* **Jika halaman dijalankan sebagai artifact yang dipublikasikan di Claude**, unduhan lewat tautan/skrip di dalam halaman dapat diblokir. Sebelum menulis halaman, panggil `Artifact` dengan `action: "capabilities"` dan pakai kapabilitas unduhan bila tersedia; jika tidak ada, beri tahu pengguna di balasan bahwa tombol Unduh bekerja penuh bila file `.html` dibuka langsung di browser (dan sediakan juga file tersebut lewat `present_files`).

### 7.5 Ekspor lain
**Unduh `.SRT`** (`HH:MM:SS,mmm --> HH:MM:SS,mmm`) dan **`.VTT`** (satu cue = satu `part`, maks 2 baris, ≥ 0,8 dtk, memakai `text`). Opsional **Unduh Audio Mix (.wav)** memakai mixdown offline yang sama.

---

## 8. Pola Kode Lain yang Wajib Ada

```js
// Loop pratinjau
let t = 0, playing = false, last = 0;
function tick(now) {
  if (playing) {
    t += Math.min((now - last) / 1000, 0.1);                    // batasi delta saat tab di-background
    if (t >= TOTAL_DURATION) { t = TOTAL_DURATION; setPlaying(false); }
  }
  last = now;
  renderFrame(t); renderOverlayDOM(t); syncAudio(t);            // VO (buffer), SFX terjadwal, ducking
  requestAnimationFrame(tick);
}
function seek(newT) { t = clamp(newT, 0, TOTAL_DURATION); VO.stop(); SFX.resetFrom(t); if (playing) VO.startAt(t); }

// Pembuat SRT
function toSRT(scenes) {
  const f = s => { const ms = Math.round(s * 1000), p = (n, l = 2) => String(n).padStart(l, '0');
    return `${p(ms / 3600000 | 0)}:${p(ms / 60000 % 60 | 0)}:${p(ms / 1000 % 60 | 0)},${p(ms % 1000, 3)}`; };
  let i = 1;
  return scenes.flatMap(s => s.parts).map(p => `${i++}\n${f(p.t0)} --> ${f(p.t1)}\n${p.text}\n`).join('\n');
}
```

---

## 9. Aksesibilitas, Ketahanan, dan Antipola

**Ketahanan**
* Semua tombol punya `aria-label`; fokus keyboard terlihat; stage `role="img"` + ringkasan.
* Bungkus `decodeAudioData`, `AudioContext`, `VideoEncoder`, `MediaRecorder`, dan unduhan dalam `try/catch`; kegagalan memunculkan *toast* berbahasa Indonesia yang menjelaskan langkah selanjutnya (mis. "VO tidak dapat dibaca, coba MP3/WAV lain").
* Pause otomatis saat tab disembunyikan (kecuali sedang ekspor jalur A). Tidak ada audio sebelum gestur pengguna.
* File VO besar (> 50 MB) → peringatan; format tak didukung → pesan jelas.

**Antipola**
* Layout landscape, switcher 16:9, teks kecil, konten di zona UI atas 11% / bawah 20%.
* Subtitle > 2 baris atau berganti < 0,8 dtk.
* Menambahkan TTS atau rekam mic kembali ke halaman (VO hanya lewat unggah).
* `Math.random()` di `renderFrame`, `setTimeout` untuk animasi, `animate-*`/`transition-*` pada elemen video, `<foreignObject>` atau font eksternal di dalam SVG ilustrasi.
* SFX menenggelamkan narasi; lompatan volume tanpa *ramp*.
* Mengunduh video dengan mengandalkan screen-record manual sebagai satu-satunya cara.

---

## 10. Mode Proyek React Remotion (hanya bila diminta eksplisit)

* `<Composition id="Explainer" component={Main} durationInFrames={fps * 20} fps={30} width={1080} height={1920} />`.
* `useCurrentFrame()`, `useVideoConfig()`, `interpolate(frame,[0,30],[0,1],{extrapolateLeft:'clamp',extrapolateRight:'clamp'})`, `spring({ frame, fps, config:{ damping: 12 } })`.
* `<Sequence from durationInFrames>` per adegan; VO pengguna diletakkan di `public/vo.mp3` dan dipasang dengan `<Audio src={staticFile('vo.mp3')} />`; SFX dengan `volume` berupa fungsi untuk *ducking*.
* Subtitle dari array `parts` berbasis `frame / fps`; ekspor `.srt` terpisah.
* **Larangan:** `animate-pulse`, `animate-bounce`, `transition-*`, `setTimeout`, `Math.random()` tanpa seed.
* Perintah: `npx remotion studio` dan `npx remotion render Explainer out/video.mp4`.

---

## 11. Checklist Kualitas (periksa sebelum menyerahkan)

**Naskah & VO**
- [ ] Hook memikat dalam 1,5 dtk; satu ide per adegan; jumlah kata sesuai anggaran; catatan sutradara terisi.
- [ ] Tidak ada TTS/rekam mic; hanya **Unggah VO** dengan waveform, durasi, offset, "Sesuaikan durasi ke VO".
- [ ] Ducking SFX dari kurva RMS VO, halus dan identik di pratinjau & ekspor.

**Visual**
- [ ] Hanya 9:16, `viewBox="0 0 540 960"`; konten di zona aman; subtitle di 68–80%.
- [ ] Semua gerak dihitung dari `t`; scrub mulus; tidak ada `Math.random()` per frame; SVG bebas `foreignObject`/aset eksternal.
- [ ] Overlay DOM dan `drawOverlay` Canvas memakai `LAYOUT` yang sama dan tampak identik.
- [ ] Closing Title Card di 1,5 dtk terakhir.

**Ekspor & fungsi**
- [ ] Tombol **Unduh Video** dengan progres, Batal, pratinjau hasil, nama file `slug-9x16.mp4`.
- [ ] Jalur A (WebCodecs + mp4-muxer) dan jalur B (MediaRecorder) dengan deteksi otomatis dan pesan jelas bila keduanya gagal.
- [ ] Audio ikut ter-render (VO + SFX); durasi video hasil = `TOTAL_DURATION`.
- [ ] Putar/Jeda/Ulangi/Scrub/Lompat adegan/Shortcut berfungsi; `.SRT`, `.VTT`, salin naskah berfungsi.
- [ ] Satu file `.html`, tanpa error konsol; cadangan bila `mp4-muxer` gagal dimuat.
