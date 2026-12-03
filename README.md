# Video Edukasi 3D: Rokok Bukan Pilihan, Masa Depan Adalah Prioritas

Komposisi Remotion 60 detik, 1920×1080 (Full HD), 16:9, 30 fps. Visual memakai perspektif, pencahayaan, bayangan, objek ilustratif, dan gerakan untuk memberi kesan 3D.

## Menjalankan
```bash
npm install
npm run dev
npm run build
```
Hasil render disimpan di `out/anti-rokok.mp4`.

## Narasi laki-laki
Teks narasi ada di `src/data.ts` pada variabel `NARRATION`. Buat voice-over bahasa Indonesia dengan suara laki-laki dewasa yang tenang, jelas, dan tegas; simpan sebagai `public/voiceover.mp3`. Musik latar opsional disimpan sebagai `public/music.mp3`.

Set `HAS_VOICEOVER` dan/atau `HAS_MUSIC` menjadi `true` di `src/data.ts` setelah file audio tersedia. Tanpa file audio, video tetap dapat dirender sebagai visual tanpa suara.
