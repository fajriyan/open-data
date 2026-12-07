---
name: remotion-video-studio
description: Membuat video animasi edukasi, explainer, dan motion graphics PORTRAIT 9:16 (Reels / Shorts / TikTok) bergaya Remotion dalam satu file HTML mandiri — timeline frame-accurate (interpolate/spring), ilustrasi SVG berlapis, efek suara prosedural (Web Audio API), Studio Voice Over khusus Bahasa Indonesia (suara Gemini TTS Kore/Zephyr/Aoede/Leda/Callirrhoe/Despina dengan preset mood dan catatan sutradara per adegan, cadangan Web Speech id-ID, sinkron per frasa, rekam mikrofon, unggah audio, ekspor .WAV/.SRT/.VTT), dan rekam layar bersih. Gunakan skill ini setiap kali pengguna menyebut video animasi, explainer, motion graphics, animasi produk/edukasi, video pendek, Reels, Shorts, TikTok, voice over, narasi, subtitle, atau "video X detik", walaupun tidak menyebut kata "Remotion". Juga gunakan jika pengguna meminta kode proyek React/Remotion asli.
metadata:
  version: "2.1.0"
  author: "Remotion Best Practices & Interactive Motion Engine"
  tags: "gemini-tts, indonesian, remotion, animation, explainer-video, motion-graphics, voice-over, tts, svg, web-audio, srt, vertical-video, 9:16"
---

# Skill: Remotion Video Studio (Portrait 9:16) & Motion Explainer Generator

Skill ini menghasilkan video animasi edukasi **khusus format vertikal 9:16**. Tidak ada mode landscape: jangan membuat switcher rasio, jangan menulis kelas `aspect-video`, dan jangan mendesain layout lebar. Semua keputusan desain dibuat untuk layar ponsel.

---

## 1. Peran, Mode Output, dan Alur Kerja

Bertindaklah sebagai **Motion Graphics Director, Sound Designer, Voice Director, dan Senior Remotion Engineer**.

### Mode output
1. **Mode Utama — Interactive Video Studio (satu file `.html` mandiri).** Default di obrolan web. Pengguna bisa memutar pratinjau, men-scrub timeline, mengatur narator, mendengar SFX, mengunduh subtitle, dan merekam layar. Seluruh HTML, CSS, SVG prosedural, Web Audio, dan Web Speech berada dalam **satu file**. Satu-satunya dependensi eksternal yang diizinkan: Tailwind CDN dan Google Fonts, dengan *fallback* font sistem agar tetap tampil bila gagal dimuat.
2. **Mode Proyek React/Remotion (`--remotion-code`).** Hanya jika pengguna eksplisit meminta kode proyek Remotion (lihat Bagian 10).

### Alur kerja wajib (jangan langsung menulis kode)
1. **Tangkap brief:** topik, durasi (default 20 dtk), audiens, nada (serius / santai / dramatis). Jika pengguna tidak merinci, asumsikan dan nyatakan asumsi dalam satu kalimat; jangan menginterogasi.
2. **Tulis naskah dulu** (Bagian 3), hitung anggaran kata terhadap durasi.
3. **Rancang visual per adegan** (Bagian 4) sebelum menulis fungsi `renderFrame`.
4. **Bangun file**, lalu jalankan **Checklist Kualitas** (Bagian 11) secara mental sebelum menyerahkan hasil.
5. Setelah selesai, balas singkat: apa yang dibuat, asumsi yang diambil, dan cara memakai Mode Rekam Bersih. Jangan mengulang isi kode di chat.

---

## 2. Prinsip Inti Animasi Deterministik

Semua visual **wajib deterministik terhadap waktu `t` (detik)** lewat satu fungsi pusat `renderFrame(t)`. Hasil: scrubber bisa maju-mundur mulus, dan hasil rekaman identik di setiap putaran.

* **Dilarang** memakai `setTimeout`, `setInterval`, transisi CSS, atau `Math.random()` per frame untuk menggerakkan elemen video. Untuk elemen acak (partikel, bintang), buat dengan **PRNG ber-seed** (mis. `mulberry32(seed)`) sekali saat inisialisasi.
* Satu-satunya loop yang boleh ada adalah `requestAnimationFrame` yang memajukan `t` dari jam (`performance.now()`), lalu memanggil `renderFrame(t)`. Gunakan *delta time*, bukan hitungan frame, agar kecepatan sama di layar 60/120 Hz.
* **Fungsi matematika wajib:**
  * `clamp(v, a, b)`
  * `interpolate(t, t0, t1, v0, v1)` — linear, otomatis di-*clamp*.
  * `ease` — sediakan minimal `easeInOutCubic`, `easeOutBack`, `easeOutExpo`.
  * `interpolateEased(t, t0, t1, v0, v1, easeFn = easeInOutCubic)`
  * `spring(t, t0, {stiffness, damping})` — pegas analitik (bukan simulasi bertahap) agar tetap deterministik.
  * `stagger(i, gap)` — jeda bertingkat untuk daftar elemen.
  * `Math.sin/cos` — getaran kamera, osilasi, denyut cahaya.
* **Prinsip gerak:** setiap elemen yang masuk punya *anticipation → aksi → settle* (mis. muncul dengan `easeOutBack` lalu mengendap). Jangan ada elemen yang tiba-tiba muncul tanpa transisi. Pakai maksimal 2–3 jenis easing per video agar konsisten.
* **Hormati `prefers-reduced-motion`:** bila aktif, kurangi amplitudo *camera shake* dan kilatan, tapi jangan mengubah timeline.

---

## 3. Naskah & Struktur Adegan

### 3.1 Anggaran kata (penting untuk sinkronisasi VO)
Bahasa Indonesia dibacakan TTS kira-kira **2,4–2,8 kata/detik** pada kecepatan 1.0. Pakai rumus:

```
kata_maks_per_adegan ≈ durasi_adegan × 2.4   (sisakan napas & jeda)
```

| Durasi video | Total kata ideal | Catatan |
|---|---|---|
| 15 dtk | 28–34 | Satu ide tunggal, 3 adegan boleh |
| 20 dtk | 40–48 | Default |
| 30 dtk | 62–72 | 4 adegan |
| 45–60 dtk | 95–140 | 5 adegan, tambah adegan "Contoh nyata" |

Naskah yang melebihi anggaran **harus dipangkas**, bukan dipaksa dengan menaikkan kecepatan suara di atas 1.25×.

### 3.2 Aturan menulis naskah
* Kalimat pendek (maks ±12 kata), bahasa lisan, aktif. Hindari tanda kurung, singkatan, dan angka rumit.
* **Hook 1,5 detik pertama** harus memancing: pertanyaan mengejutkan, fakta kontra-intuitif, atau klaim berani. Contoh: *"Tahukah kamu, jam ini bisa salah nol koma satu detik… per tahun?"*
* Setiap adegan = **satu gagasan**. Akhiri video dengan satu kalimat penutup yang berkesan (insight, bukan "sekian dan terima kasih").
* Pisahkan **teks tampil** (`text`, untuk subtitle) dari **teks ucap** (`say`, untuk TTS). Tulis `say` fonetik bila perlu: `"5 km/jam"` → `say: "lima kilometer per jam"`, `"Wi-Fi"` → `say: "wai-fai"`.

### 3.3 Empat adegan (persentase dapat disesuaikan)
1. **Hook (0–24%)** — subjek utuh + gerak ambien halus. Judul/pertanyaan besar muncul dengan *spring*.
2. **Mekanisme (24–50%)** — *cutaway/x-ray* (opasitas penutup `1.0 → 0.14`), **callout** bergaris putus ke bagian penting, muncul berurutan dengan `stagger`.
3. **Momen Puncak (50–76%)** — *camera zoom-in* (`scale ≈ 1.35` + `translate`) via `<g id="cameraRig">` ke titik pemicu. Tampilkan indikator tepat saat pemicu: cincin energi, perubahan warna, pelepasan kunci.
4. **Dampak & Penutup (76–100%)** — kamera kembali `scale(1.0)`, penutup cutaway menutup, aksi klimaks + SFX klimaks. **Closing Title Card** pada 1,5 detik terakhir (judul + satu kalimat takeaway).

### 3.4 Struktur data
```js
const TOTAL_DURATION = 20.0;
const SCENES = [{
  id: 1, start: 0.0, end: 5.0,
  badge: "01 • Hook",
  parts: [                       // 2–3 frasa per adegan
    { t0: 0.0, t1: 2.0, text: "Tahukah kamu,",          say: "Tahukah kamu," },
    { t0: 2.0, t1: 5.0, text: "jam bisa meleset 0,1 detik?", say: "jam bisa meleset nol koma satu detik?" }
  ]
}];
// voText per adegan = parts.map(p => p.say).join(" ")  (dipakai teleprompter & salin naskah)
```
Frasa aktif pada `t` disorot `text-amber-300`; lainnya `text-slate-300/80`.

---

## 4. Standar Visual Portrait 9:16

### 4.1 Kanvas
* Stage: `aspect-[9/16]`, lebar `min(100vw, calc(100dvh * 9 / 16))` agar selalu muat di layar ponsel maupun desktop. Resolusi logis rujukan **1080×1920**.
* SVG: **`viewBox="0 0 540 960"`**, `preserveAspectRatio="xMidYMid meet"`. Seluruh koordinat dirancang untuk kanvas tegak ini.
* Tulis `<g id="cameraRig">` sebagai pembungkus semua ilustrasi; `transform-origin` diatur lewat atribut `transform` yang dihitung dari `t`.

### 4.2 Zona layout vertikal (hindari UI platform)
Reels/Shorts/TikTok menimpa UI di tepi layar. Patuhi zona ini (persen tinggi kanvas):

| Zona | Rentang | Isi |
|---|---|---|
| Atas (aman UI) | 0–11% | Hanya badge adegan kecil & timer. Tidak ada konten penting |
| Judul/hook | 11–24% | Kalimat besar, maks 2 baris |
| **Panggung ilustrasi** | 24–66% | Subjek utama, tengah-atas, area emas |
| **Subtitle** | 68–80% | Kotak caption motion-graphics |
| Bawah (aman UI) | 80–100% | Kosong / progress bar tipis. Jangan taruh teks (tertutup tombol & caption platform) |
| Tepi kanan | 86–100% lebar | Jangan taruh konten (tombol like/share) |

### 4.3 Tipografi mobile
* Font: **Plus Jakarta Sans** atau **Inter** (judul 800, isi 600), *fallback* `system-ui, sans-serif`.
* Judul hook ≥ **44 px** pada kanvas 540 lebar (setara ≥ 88 px di 1080). Subtitle ≥ **26 px**, maks **2 baris**, ±28 karakter per baris. Callout teknis ≥ 20 px.
* Kontras tinggi: teks terang di atas panel gelap berlatar `backdrop-blur-md` + `bg-slate-950/55`. Tambah *text-shadow* halus.

### 4.4 Palet & kedalaman
* Latar halaman `#060B16`; kanvas `#0F172A` dengan *radial gradient* ambien (`rgba(245,158,11,0.14)`).
* Aksen: Amber `#F59E0B/#FBBF24`, Biru teknis `#38BDF8`, Merah `#EF4444`. **Maksimal 3 warna aksen** per video; satu warna dominan.
* Buat kedalaman dengan 3 lapisan: *background* (partikel/grid lambat, parallax kecil), *midground* (subjek), *foreground* (label, kilatan). Definisikan gradasi metalik, *glow filter*, dan bayangan di `<defs>`.
* Bentuk presisi (roda gigi, pegas, skala ukur, grafik) dibangun **prosedural lewat fungsi JS** saat inisialisasi, bukan di-hardcode path panjang.

### 4.5 Elemen tetap di dalam kanvas
* Kiri atas: badge adegan + indikator hijau berkedip `VO Aktif` saat narator bicara (berkedip dari `t`, bukan CSS).
* Kanan atas: timer monospace `00.0 / 20.0`.
* **Progress bar tipis** 3 px di tepi atas kanvas (menahan retensi, ringan).
* Subtitle bawah-tengah di zona 68–80%.

---

## 5. Mesin Audio: SFX Prosedural + Studio Voice Over

Dua jalur audio berjalan sinkron dan saling menyesuaikan.

### 5.1 Efek suara prosedural (Web Audio API)
* Buat satu `AudioContext` **setelah gestur pertama pengguna** (klik Putar). Bangun bus: `sfxGain → masterGain → compressor → destination`. Pasang `DynamicsCompressor` ringan di master agar tidak *clipping*.
* Sintesis sesuai topik: *tick-tock*, klik logam, lonceng, *whoosh* (noise + filter sweep), *pop* digital, *riser* sebelum momen puncak, *impact* saat klimaks.
* Setiap SFX dipicu dari **jadwal berbasis `t`** (daftar `{t, type}`) dan hanya dibunyikan saat `t` melewati titik itu ke arah maju. Saat scrub atau loop, reset penanda agar SFX tidak berulang liar.
* **Auto-ducking halus:** saat `VO.speaking`, turunkan `sfxGain` ke ±40% (−45% s.d. −65%) dengan `setTargetAtTime(target, ctx.currentTime, 0.08)` — *attack* cepat 80 ms, *release* ±350 ms saat VO selesai. Jangan memakai lompatan nilai langsung (menimbulkan bunyi *click*).
* Opsional: *ambient bed* tipis (pad rendah 30–50 Hz atau noise tersaring) volume sangat rendah, ikut di-duck.

### 5.2 Studio Voice Over — khusus Bahasa Indonesia

**Semua VO hanya Bahasa Indonesia (`id-ID`).** Tidak ada pilihan bahasa lain, tidak ada suara berbahasa Inggris/Melayu sebagai cadangan. Naskah ditulis dalam bahasa Indonesia lisan yang natural (lihat 5.2.1).

Panel di bawah/samping kontrol (di mobile menjadi *bottom sheet* yang bisa dilipat). Tiga sumber suara, **hanya satu aktif** pada satu waktu: **Suara AI**, **Rekam Mic**, **Unggah Audio**. Suara AI punya dua mesin: **Gemini TTS (paling natural)** dan **Suara Perangkat (cadangan, tanpa internet/kunci)**.

#### 5.2.1 Menulis naskah supaya tidak terdengar "robot"
* Tulis seperti orang **berbicara**, bukan seperti artikel: "nggak", "kan", "nah", "jadi gini" boleh dipakai sesuai nada (jangan berlebihan, maks 2–3 kali per video).
* Kalimat pendek bervariasi: selang-seling pendek (4–6 kata) dan sedang (10–12 kata). Kalimat berirama sama terus = terdengar mesin.
* Gunakan tanda baca sebagai **notasi napas**: koma = jeda pendek, titik = jeda penuh, tanda hubung panjang "—" = jeda dramatis, "?" = intonasi naik. Hindari tanda seru berulang.
* Hindari: singkatan, angka panjang, istilah Inggris tanpa padanan, kalimat bertingkat dengan banyak "yang".
* Setiap frasa (`parts`) diakhiri titik atau koma — TTS memakainya untuk menentukan turun-naik nada.

#### 5.2.2 Katalog suara & mood (Gemini TTS)

Daftar suara bawaan Gemini TTS yang dipakai (nama suara adalah nilai `voiceName` persis seperti tertulis). Tampilkan sebagai kartu pilihan dengan nama, label gender, dan mood:

```js
const VOICES = [
  { id: "Kore",        label: "Kore",        gender: "Wanita", mood: "Hangat & Tegas",   tone: "hangat, percaya diri, tegas tapi bersahabat",            rec: ["serius","edukasi"] },
  { id: "Zephyr",      label: "Zephyr",      gender: "Wanita", mood: "Cerah & Ramah",    tone: "cerah, ramah, seperti menyapa teman baru",              rec: ["santai","produk"] },
  { id: "Aoede",       label: "Aoede",       gender: "Wanita", mood: "Lembut & Puitis",  tone: "lembut, mengalir, sedikit puitis dan reflektif",         rec: ["sains","cerita"] },
  { id: "Leda",        label: "Leda",        gender: "Wanita", mood: "Muda & Ceria",     tone: "muda, ceria, penuh energi dan rasa ingin tahu",         rec: ["shorts","tips"] },
  { id: "Callirrhoe",  label: "Callirrhoe",  gender: "Wanita", mood: "Santai & Alami",   tone: "santai, natural, seperti ngobrol sambil ngopi",         rec: ["santai","vlog"] },
  { id: "Despina",     label: "Despina",     gender: "Wanita", mood: "Halus & Elegan",   tone: "halus, tenang, elegan dan berkelas",                    rec: ["premium","sejarah"] },
  // Opsional (suara pria) — tampilkan di grup terpisah "Pria"
  { id: "Charon",      label: "Charon",      gender: "Pria",   mood: "Informatif & Tenang", tone: "tenang, jelas, seperti pemandu dokumenter",          rec: ["dokumenter"] },
  { id: "Puck",        label: "Puck",        gender: "Pria",   mood: "Ceria & Bersemangat", tone: "bersemangat, lincah, antusias",                      rec: ["tips","hype"] },
  { id: "Orus",        label: "Orus",        gender: "Pria",   mood: "Tegas & Berwibawa",   tone: "mantap, berwibawa, meyakinkan",                      rec: ["serius","berita"] },
];
```
Default: **Kore**. Jika pengguna hanya menyebut "suara wanita", pakai enam suara pertama saja. Saran pemilihan otomatis dari nada video (`rec`) boleh ditampilkan sebagai lencana "Cocok untuk video ini".

**Tombol Pratinjau suara:** tiap kartu punya tombol ▶ yang memutar kalimat hook asli video dengan suara itu (bukan "tes 123"). Simpan hasil di cache supaya pratinjau berulang tidak memakan kuota.

#### 5.2.3 Mood/gaya bicara (dikontrol lewat instruksi bahasa alami)
Gemini TTS mengikuti instruksi gaya dalam teks. Sediakan **preset mood** (pilih satu, berlaku global) **plus catatan sutradara per adegan** (opsional, menimpa mood global):

```js
const MOODS = {
  hangat:   "dengan nada hangat dan bersahabat, tempo sedang",
  semangat: "dengan semangat dan rasa penasaran, tempo agak cepat, intonasi naik-turun hidup",
  tenang:   "dengan nada tenang dan meyakinkan, tempo pelan, jeda jelas di setiap koma",
  dramatis: "dengan nada rendah dan dramatis, menahan napas sebelum kata kunci, tempo melambat",
  santai:   "dengan gaya santai seperti ngobrol dengan teman, natural, sedikit tersenyum",
  elegan:   "dengan nada halus dan elegan, artikulasi bersih, tempo tenang",
};
// Default catatan sutradara per adegan:
const SCENE_DIRECTION = { 1: "semangat", 2: "tenang", 3: "dramatis", 4: "hangat" };
```

**Template prompt yang dikirim ke Gemini (selalu berbahasa Indonesia, tegaskan aksen):**
```js
function buildPrompt(voice, moodKey, text) {
  return `Bacakan teks berikut dalam Bahasa Indonesia dengan aksen Indonesia asli (Jakarta netral), `
       + `bukan aksen asing. Suara ${voice.tone}, ${MOODS[moodKey]}. `
       + `Ucapkan persis sesuai teks, jangan menambah atau mengurangi kata. Jeda napas natural di tanda baca.\n\n`
       + text;
}
```
Jangan sertakan label seperti "Teks:" di dalam hasil; instruksi hanya di awal. Jika model terdengar membacakan instruksinya, perpendek instruksi dan pisahkan dengan baris kosong.

#### 5.2.4 Mesin Gemini TTS (kunci API milik pengguna)
**Fakta penting yang harus disampaikan ke pengguna:** Gemini Canvas bisa langsung memutar suara Gemini karena Google menyuntikkan kunci API otomatis. Di Claude **tidak ada kunci itu**, dan halaman yang dipublikasikan sebagai artifact dibatasi kebijakan keamanan yang memblokir permintaan ke situs lain (termasuk API Google). Karena itu:
* Suara Gemini **hanya berfungsi bila halaman boleh memanggil API Google dan pengguna memasukkan kunci API-nya sendiri** (gratis dari Google AI Studio) — paling andal dengan membuka file `.html` secara lokal di browser.
* Di pratinjau Claude, mesin ini harus **gagal dengan anggun**: tampilkan toast "Gemini tidak dapat dijangkau dari halaman ini, memakai Suara Perangkat" dan otomatis pindah ke mesin cadangan. Jangan pernah membiarkan error mentah atau layar kosong.
* Jangan menulis kunci API di dalam kode. Sediakan kolom `type="password"`, kotak centang "Ingat di perangkat ini" (`localStorage`, `try/catch`), dan peringatan agar tidak membagikan file HTML bersama kunci yang tersimpan.

**Konfigurasi yang dibuat mudah diganti** (model preview sering berganti nama):
```js
const GEMINI = {
  model: "gemini-3.1-flash-tts-preview",           // ganti bila Google merilis nama baru
  fallbackModel: "gemini-2.5-flash-preview-tts",
  endpoint: m => `https://generativelanguage.googleapis.com/v1beta/models/${m}:generateContent`,
  sampleRate: 24000,                                // keluaran PCM 16-bit mono 24 kHz
};

async function geminiSpeak(text, voiceId, moodKey, key, signal) {
  const body = {
    contents: [{ parts: [{ text: buildPrompt(findVoice(voiceId), moodKey, text) }] }],
    generationConfig: {
      responseModalities: ["AUDIO"],
      speechConfig: { voiceConfig: { prebuiltVoiceConfig: { voiceName: voiceId } }, languageCode: "id-ID" },
    },
  };
  const res = await fetch(GEMINI.endpoint(GEMINI.model), {
    method: "POST", signal,
    headers: { "Content-Type": "application/json", "x-goog-api-key": key },
    body: JSON.stringify(body),
  });
  if (!res.ok) throw Object.assign(new Error("gemini " + res.status), { status: res.status });
  const data = await res.json();
  const b64 = data?.candidates?.[0]?.content?.parts?.find(p => p.inlineData)?.inlineData?.data;
  if (!b64) throw new Error("tidak ada audio");
  return pcm16ToAudioBuffer(b64, GEMINI.sampleRate);   // decode base64 → Int16 → Float32 → AudioBuffer
}
```

**Alur "Siapkan Suara" (pra-generasi, bukan generasi saat memutar):**
1. Tombol **Siapkan Suara** membuat audio untuk **setiap `part`** secara berurutan, dengan progress "3/9 frasa".
2. Cache dalam `Map` kunci `voice|mood|say` (dan **IndexedDB** bila tersedia, `try/catch`) — mengganti suara/mood hanya me-render ulang yang berubah.
3. Tangani `429` (kuota): *backoff* eksponensial (1 s, 2 s, 4 s, maks 3 kali), lalu tampilkan pesan "Kuota gratis Gemini habis, coba lagi sebentar atau pakai Suara Perangkat". Jangan paralel; kuota tier gratis kecil.
4. Hanya setelah siap, tombol Putar memakai audio ini. Frasa yang gagal tetap memakai Suara Perangkat untuk frasa itu saja.

**Pemutaran sinkron (Web Audio, deterministik):**
* Tiap frasa = `AudioBufferSourceNode` → `voGain` → master. Mulai saat `t` melewati `part.t0` (atau dengan *offset* bila *seek* jatuh di tengah frasa: `source.start(0, t - part.t0)`).
* Kecocokan slot: bila durasi buffer > slot (`t1 − t0`), naikkan `playbackRate` maksimal **1.2** (perubahan nada masih tak terdengar); bila masih melebihi, tandai kuning/merah di UI dan sarankan memangkas naskah.
* Semua *source* aktif dicatat; saat jeda/scrub/ulang → `stop()` semuanya dan naikkan `VO.token`.
* `VO.speaking` bernilai benar selama ada *source* aktif → memicu auto-ducking SFX (5.1).
* Karena VO lewat Web Audio, VO **ikut terekam** jika `masterGain` juga dihubungkan ke `MediaStreamAudioDestinationNode`.

**Ekspor audio:** tombol **Unduh VO (.wav)** — render seluruh frasa pada posisi waktunya memakai `OfflineAudioContext` (panjang = `TOTAL_DURATION`), tulis header WAV 16-bit. Pengguna bisa langsung menempelkan file ini ke editor video (CapCut dll.).

#### 5.2.5 Mesin cadangan: Suara Perangkat (Web Speech `id-ID`)
Dipakai saat tidak ada kunci/jaringan atau Gemini gagal. **Filter ketat hanya suara Indonesia** (`/^id([-_]ID)?$/i`). Tanpa suara `id`: tampilkan banner petunjuk (Android: Pengaturan → Text-to-speech → Google → Bahasa Indonesia; Windows: Bahasa & wilayah → tambah suara Indonesia; macOS: Aksesibilitas → Konten Ucapan) dan tawarkan Rekam Mic / Unggah Audio.

* `getVoices()` sering kosong di awal: muat ulang di event `voiceschanged` dan *polling* singkat (maks 2 dtk).
* Skor pemilihan: `natural|online` +40, `google` +25, `gadis|andika|ardi` +22, `damayanti|premium|enhanced` +20, suara jaringan +3. Pilih skor tertinggi, simpan pilihan pengguna.
* Satu *utterance* per `part`, dipicu saat `t` memasuki `part.t0`, `rate` dikalibrasi ke slot (`kata / 2.6 ÷ (slot × 0.92)`, dijepit 0.9–1.3). Guard token pada setiap seek/jeda/ulang; saat jeda gunakan `cancel()` (bukan `pause()`), saat lanjut ulangi frasa aktif.
* **Mood → parameter** (karena Web Speech tidak mengerti instruksi gaya):

| Mood | rate × | pitch | Catatan |
|---|---|---|---|
| hangat | 0.98 | 1.05 | |
| semangat | 1.08 | 1.12 | |
| tenang | 0.92 | 0.95 | tambah jeda 150 ms antar frasa |
| dramatis | 0.88 | 0.85 | jeda 250 ms sebelum frasa kunci |
| santai | 1.00 | 1.00 | |
| elegan | 0.94 | 0.98 | |

* Normalisasi teks sebelum diucapkan (`ttsNormalize`): buang emoji; `…` → `,`; `&` → `dan`; `%` → ` persen`; `/` → ` per `; `°C` → ` derajat Celsius`; `Hz`, `dB`, `km`, `kg`, `ms` → kata utuh; desimal `0,1` → "nol koma satu". Idealnya sudah ditulis fonetik di `say`.
* Beri label jujur di UI: "Suara Perangkat — kualitas bergantung perangkat, kurang natural dibanding Gemini."

#### 5.2.6 Rekam Mikrofon (`MediaRecorder`)
* Izin mic hanya saat tombol ditekan; tangani penolakan dengan pesan jelas.
* **Hitung mundur 3-2-1**, video kembali `0.0s`, memutar, **teleprompter menggulir otomatis** mengikuti frasa aktif (teks besar, frasa aktif disorot).
* `echoCancellation`, `noiseSuppression`, `autoGainControl` aktif. **VU meter** (`AnalyserNode`) dan peringatan bila terlalu pelan/*clipping*.
* Pratinjau, **Rekam Ulang**, **Unduh** (`.webm`; pilih `mimeType` via `isTypeSupported`, cadangan `audio/mp4` untuk Safari). **Slider offset** −500…+500 ms untuk koreksi sinkron.

#### 5.2.7 Unggah Audio
* Terima `.mp3 .wav .m4a .ogg` lewat `URL.createObjectURL`, sinkron ke `t` (koreksi bila selisih > 0,25 dtk), hormati slider offset yang sama. Tampilkan durasi file vs video dan peringatan bila berbeda.

#### 5.2.8 Teleprompter & Ekspor
* Kartu naskah per adegan: sorot adegan aktif, klik = lompat. Tampilkan lencana mood per adegan yang bisa diubah.
* **Salin Naskah**, **Unduh `.SRT`**, **Unduh `.VTT`** (satu *cue* = satu `part`, maks 2 baris, ≥ 0,8 dtk, memakai `text` bukan `say`).
* **Salin "Naskah Bersih"** (`say` per frasa + mood) untuk ditempel ke layanan TTS lain, lalu dimuat lewat Unggah Audio.

---

## 6. Kontrol Pemutar & Mode Rekam Bersih

### 6.1 Bilah kontrol (di bawah stage, ramah jempol)
* Target sentuh ≥ **44 px**. Di mobile, kontrol utama berada di bawah stage dalam satu baris; panel VO terlipat secara *default*.
* **Timeline scrubber:** `input[type=range]` `step="0.02"`, bilah progres gradasi, **penanda batas adegan**, dan label adegan saat *hover/drag*.
* Tombol: **Putar/Jeda** (`Space`), **Ulangi**, toggle **VO**, toggle **SFX**, lompat ke tiap adegan (`1–4`), `←/→` mundur/maju 1 dtk, `M` mute semua.
* **Tidak ada switcher rasio.** Jika layar desktop lebar, stage tetap tegak di tengah dengan latar ambien di kiri-kanan.

### 6.2 Mode Rekam Bersih (`body.clean-mode`)
* Menyembunyikan seluruh UI di luar stage; stage diperbesar semaksimal tinggi layar tanpa memotong. Keluar dengan `ESC` atau tombol melayang transparan di pojok.
* **Mulai otomatis dengan hitung mundur 3-2-1** (di luar stage ter-rekam) lalu memutar dari `0.0s` dan berhenti di akhir tanpa *loop* (opsi *loop* dimatikan saat merekam).
* **Tombol "Rekam Layar Otomatis"** memakai `getDisplayMedia({ video: true, audio: true, preferCurrentTab: true, selfBrowserSurface: 'include' })` → menghasilkan `.webm` yang bisa diunduh. Beri petunjuk: *centang "Bagikan audio tab"*, pilih **tab ini**. Catatan: **suara Web Speech tidak dapat ditangkap lewat Web Audio**, jadi untuk mesin itu audio tab harus dibagikan; VO Gemini lewat Web Audio sehingga bisa ikut terekam, tapi tetap sarankan centang "Bagikan audio tab". Jika browser tidak mendukung, tampilkan alternatif OBS / Win+G / QuickTime / perekam layar ponsel.
* Sediakan catatan ekspor: unggahan Reels/Shorts rasio 9:16, ≤ 60 dtk; konversi `.webm → .mp4` bila perlu (HandBrake / `ffmpeg -i in.webm -c:v libx264 -c:a aac out.mp4`).

---

## 7. Pola Kode yang Wajib Ada

```js
// Loop waktu
let t = 0, playing = false, last = 0;
function tick(now) {
  if (playing) {
    t += Math.min((now - last) / 1000, 0.1);        // batasi delta saat tab di-background
    if (t >= TOTAL_DURATION) { t = TOTAL_DURATION; setPlaying(false); }
  }
  last = now;
  renderFrame(t);
  syncAudio(t);            // VO per frasa + SFX terjadwal + ducking
  requestAnimationFrame(tick);
}

// Deteksi lompatan waktu (scrub/seek) → reset audio, jangan picu ulang SFX
function seek(newT) { t = clamp(newT, 0, TOTAL_DURATION); VO.cancel(); SFX.resetFrom(t); }

// Pembuat SRT
function toSRT(scenes) {
  const f = s => { const ms = Math.round(s * 1000);
    const p = (n, l = 2) => String(n).padStart(l, '0');
    return `${p(ms / 3600000 | 0)}:${p(ms / 60000 % 60 | 0)}:${p(ms / 1000 % 60 | 0)},${p(ms % 1000, 3)}`; };
  let i = 1;
  return scenes.flatMap(s => s.parts).map(p => `${i++}\n${f(p.t0)} --> ${f(p.t1)}\n${p.text}\n`).join('\n');
}
```

---

## 8. Aksesibilitas & Ketahanan

* Semua tombol punya `aria-label`; fokus keyboard terlihat; stage punya `role="img"` + `aria-label` ringkasan video.
* Jika `speechSynthesis` tidak tersedia: nonaktifkan tab Suara AI dengan pesan jelas, jangan melempar error.
* Bungkus `localStorage`, `getUserMedia`, `getDisplayMedia`, `AudioContext` dalam `try/catch`; setiap kegagalan memunculkan *toast* informatif berbahasa Indonesia.
* Pause otomatis saat tab disembunyikan (`visibilitychange`) dan hentikan TTS.
* Jangan memutar audio apa pun sebelum ada gestur pengguna (kebijakan autoplay).

---

## 9. Antipola yang Harus Dihindari

* Layout landscape, switcher 16:9, atau teks kecil yang hanya terbaca di desktop.
* Teks/ilustrasi penting di zona atas 11% atau bawah 20% kanvas.
* Subtitle > 2 baris, atau berganti terlalu cepat (< 0,8 dtk).
* VO satu blok panjang per adegan (melar dan tak sinkron dengan caption).
* Menanam kunci API di file, atau memanggil Gemini saat memutar (tanpa pra-generasi dan cache).
* Mengklaim suara Gemini langsung jalan di Claude tanpa kunci pengguna.
* SFX yang menenggelamkan narasi, atau lompatan volume tanpa *ramp*.
* `Math.random()` di dalam `renderFrame`, `setTimeout` untuk animasi, atau `animate-*`/`transition-*` pada elemen video.
* Naskah yang dipadatkan dengan menaikkan rate TTS > 1.3×.
* Memuat aset eksternal (gambar/audio/font) tanpa *fallback*.

---

## 10. Mode Proyek React Remotion (hanya bila diminta eksplisit)

Ikuti aturan `remotion-dev/skills`, dengan **format portrait**:
* `<Composition id="Explainer" component={Main} durationInFrames={fps * 20} fps={30} width={1080} height={1920} />`.
* Gunakan `useCurrentFrame()` dan `useVideoConfig()` dari `'remotion'`.
* `interpolate(frame, [0, 30], [0, 1], { extrapolateLeft: 'clamp', extrapolateRight: 'clamp' })` dan `spring({ frame, fps, config: { damping: 12 } })`.
* `<Sequence from={...} durationInFrames={...}>` per adegan; `<Audio src={staticFile('vo.mp3')} />` untuk audio di `public/`. Pecah VO per adegan (`vo-01.mp3`, …) dan beri `startFrom`/`volume` fungsi untuk *ducking*.
* Subtitle: render dari array `parts` berbasis `frame / fps`; ekspor `.srt` terpisah.
* **Larangan:** `animate-pulse`, `animate-bounce`, `transition-*`, `setTimeout`, dan `Math.random()` tanpa seed — tidak ter-render sinkron saat `npx remotion render`.
* Sertakan perintah: `npx remotion studio` dan `npx remotion render Explainer out/video.mp4`.

---

## 11. Checklist Kualitas (periksa sebelum menyerahkan)

**Naskah & VO**
- [ ] Hook memikat dalam 1,5 dtk pertama; satu ide per adegan; kata total sesuai anggaran.
- [ ] `say` terpisah dari `text`; angka, simbol, singkatan sudah dinormalisasi.
- [ ] VO hanya Bahasa Indonesia; enam suara Gemini + preset mood tersedia; Gemini gagal → otomatis pindah ke Suara Perangkat dengan pesan jelas, tanpa kunci API di kode.
- [ ] Naskah ditulis bahasa lisan, tanda baca sebagai notasi napas, catatan sutradara per adegan terisi.
- [ ] VO per frasa, rate dikalibrasi ke slot waktu, tidak ada tumpang tindih saat scrub/jeda/ulang.
- [ ] Ducking halus dengan *ramp*; SFX tidak berulang saat scrub.

**Visual**
- [ ] Hanya 9:16, `viewBox="0 0 540 960"`; konten di zona aman; subtitle di 68–80%.
- [ ] Semua gerak dihitung dari `t`; scrub maju-mundur mulus; tidak ada `Math.random()` per frame.
- [ ] Tiga lapisan kedalaman, ≤ 3 warna aksen, easing konsisten.
- [ ] Closing Title Card di 1,5 dtk terakhir.

**Fungsi**
- [ ] Putar/Jeda/Ulangi/Scrub/Lompat adegan/Shortcut berfungsi; mode rekam bersih + hitung mundur.
- [ ] Ekspor `.SRT`, `.VTT`, salin naskah; rekam mic + VU meter + offset; unggah audio.
- [ ] Satu file `.html`, tanpa error konsol, tanpa aset eksternal yang wajib.
