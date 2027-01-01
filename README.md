# Tesla Canvas Player

Tesla tarayıcısında **hareket halindeyken** video oynatma denemesi.

## Neden
Standart `<video>` etiketi sürüş sırasında kilitlenir. Bu proje WebCodecs API ile MP4'ü demux edip (mp4box.js), kareleri canvas'a çiziyor; böylece video engine kısıtına takılmıyor.

## Kullanım
1. `index.html` dosyasını bir statik host'a koy (GitHub Pages, Vercel, kendi sunucun).
2. Canva'dan **H.264** olarak export ettiğin MP4'ü seç.
3. Oynat'a bas.

## Notlar
- HEVC codec Tesla'da WebCodecs'te desteklenmeyebilir; Canva export'unu H.264 yap.
- Ses tarafı şimdilik sadeleştirildi; iskelet duruyor.
- Test: park halinde ve hareket halinde iki senaryoyu karşılaştır.

## Repo
bkiziltepe/tesla-canvas-player
